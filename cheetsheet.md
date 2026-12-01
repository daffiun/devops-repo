akun = labadmin, 
password =  labadminpass123

akun fluent-bit : fluentbit_user 

cara masuk ke psql : 
    docker compose exec postgres-db psql -U labadmin -d labdb

1. Alur log end to end : 
    {
        docker compose ps --all (buat liat semua container + portnya)
    }
    - container generator print teks -> Docker engine ngarahin ke portnya Fluentbit(alamat host 127.0.0.1:24224) -> fluentbit menerima dan mengirim ke PostgreSQL -> Postgre nyatet ke logs.fluentbit
    - kalau fluentd-address diganti jadi fluent-bit:24224 akan gagal kirim log soalnya yang mengirim log adalah Docker engine di host bukan container. dimana Docker engine hanya tahu alamat host(127.0.0.1:24224), gk tahu nama DNS internal fluent-bit jadinya ya percuma

2. Verifikasi record dan JSONB
    {
        (di dalam psql)
        SELECT tag, count(*) AS total FROM logs.fluentbit GROUP BY tag ORDER BY total DESC;
        SELECT pg_typeof(data), count(*) FROM logs.fluentbit GROUP BY pg_typeof(data);
    }
    - container_name, source, dan isi log semuanya disimpan di 1 kolom bernama data yang tipenya jsonb. isi pesan aplikasi (severity, service, dll) masih nempel sebagai string di data->>'log'
    - biar severity bisa di-query sendiri: pasang [PARSER] JSON dan [FILTER] di fluent-bit.conf supaya string di data.log dipecah jadi field jsonb sebelum masuk database

3. Konfigurasi output PostgreSQL  
    {
        cat fluent-bit/fluent-bit.conf 
        docker compose exec -T postgres-db psql -U fluentbit_user -d labdb -c "SHOW search_path;"
    }
    - Di fluent-bit.conf hanya tertulis Table fluentbit tanpa nama schema. Fluent Bit tahu harus menulis ke schema logs karena saat inisialisasi database (01-init-logging.sh), akun fluentbit_user sudah diatur default search_path-nya ke logs, public
    - kalau muncul error "relation fluentbit does not exist", cek 3 hal: (1) Apakah search_path akun fluentbit_user sudah mengarah ke logs, (2) Apakah tabel logs.fluentbit benar-benar sudah terbentuk (\dt logs.*), dan (3) Apakah skrip init sempat terlewat karena volume pg-data lama masih ada

4. Least privilege akun ingest
    {
        (di dalam psql, schema pakai \dn+ bukan \dp)
        \dp logs.fluentbit
        \dn+ logs
    }
    - di \dp logs.fluentbit muncul fluentbit_user=ar/labadmin (a = INSERT, r = SELECT). di \dn+ logs muncul fluentbit_user=UC/labadmin (U = Usage, C = Create). sengaja gk dikasih w (UPDATE) dan d (DELETE)
    - Jika fluentbit_user bocor, penyerang hanya bisa menyuntikkan log palsu (INSERT) atau membaca log (SELECT), tapi tidak bisa menghapus/mengubah barang bukti insiden yang sudah tercatat. Jika admin bocor, penyerang bisa menghapus seluruh tabel (DROP/DELETE) dan menguasai seluruh database.

5. Buffering saat backend mati
    {
        ./scripts/test-buffering.sh (simulasi matiin DB, kirim log, nyalain DB lagi)
        docker compose logs --tail 200 fluent-bit (liat isi log / pesan retry)
    }
    - Saat postgresql dimatikan, fluent bit memunculkan pesan retry atau gagal koneksi, tapi tidak mati. ini dikarenakan Filesystem buffer (/var/log/flb-storage) mengambil alih menahan log di disk. begitu postgresql nyala lagi antrean log langsung dikirim sehingga jumlah baris di database bertambah
    - kriteria PASS bukan "tidak ada pesan error", soalnya error koneksi saat DB mati memang harus muncul (bukti sistem mendeteksi gangguan). yang diuji: collector tetap hidup dan data tidak hilang setelah DB pulih

6. Monitoring collector
    {
        curl -fsS http://127.0.0.1:2020/api/v1/health | python3 -m json.tool
        curl -fsS http://127.0.0.1:2020/api/v1/metrics | python3 -m json.tool
    }
    - Metrics menampilkan statistik internal Fluent-Bit: berapa record yang masuk(input_records), berapa yang berhasil keluar (output_proc_records), berapa yang gagal (output_errors), dan berapa yang sedang diulang (output_retries). 
    - health ok tapi tabel tidak bertambah, maka liat dulu input_records (ngecek apakah memang masuk ke fluent bit lognya). lalu output_errors atau output_retries (apakah fluent bit gagal menulis ke PostgreSQL)

7. Rekonsiliasi kelengkapan event
    {
        (di dalam psql)
        SELECT tag, count(*) AS total_tersimpan FROM logs.fluentbit GROUP BY tag ORDER BY tag;

        docker compose up -d postgres-db fluent-bit
        sleep 10

        ./scripts/generate-logs.sh
        sleep 25

        
    }
    - tiap generator print 20 baris per run (3 generator = 60 baris). kalau di DB kurang, berarti masih ngantre di buffer atau ke-drop sebelum collector siap. kalau lebih dari 20, itu karena retry kirim ulang log yang dikira gagal (at-least-once delivery)
    - cara cegah record ganda: kasih ID unik (event_id/UUID) di tiap log dari aplikasi, lalu pasang UNIQUE constraint di database atau filter duplikatnya pas query

8. Redaction dengan nilai canary
    {
        1. tambah token palsu (misal CANARY_999) di printf generator-auth di compose.yaml
        2. tambah filter di fluent-bit/fluent-bit.conf (antara [INPUT] dan [OUTPUT]):
            [FILTER]
                Name   modify
                Match  *
                Set    log [REDACTED]
        3. restart lalu cek di DB (harus 0):
            docker compose up -d --force-recreate fluent-bit generator-auth
            docker compose exec -T postgres-db psql -U labadmin -d labdb -c "SELECT count(*) FROM logs.fluentbit WHERE data->>'log' ILIKE '%CANARY_999%';"
    }
    - selain PostgreSQL, canary bisa bocor di: file buffer disk fluent-bit (/var/log/flb-storage), output stdout debug fluent-bit, atau log internal Docker daemon di host

9. Kebijakan retensi
    {
        (ada di bagian bawah queries/analysis.sql)
        DELETE FROM logs.fluentbit WHERE time < CURRENT_TIMESTAMP - INTERVAL '7 days';
    }
    - hapus log lama (>7 hari) wajib biar disk gak penuh. sebaiknya dijalankan terjadwal per batch kecil atau pakai partisi waktu biar tabel gak nge-lock
    - risiko kolom time pakai TIMESTAMP WITHOUT TIME ZONE: gak nyimpen info zona waktu (WIB vs UTC), kalau ada container beda jam urutan kejadian antar-service bisa meleset 7 jam dan retensi bisa salah motong data

10. Ekspor log sebagai evidence
    {
        docker compose exec -T postgres-db psql -U labadmin -d labdb -c "\copy (SELECT time, tag, data FROM logs.fluentbit ORDER BY time DESC LIMIT 20) TO '/tmp/evidence.csv' CSV HEADER"
        docker compose cp postgres-db:/tmp/evidence.csv ./evidence.csv
        sha256sum evidence.csv
    }
    - selain file & hash sha256sum (buktiin file gak diedit), ekspor bukti harus disertai rentang waktu query, zona waktu yang dipakai, dan perintah SQL-nya
    - PostgreSQL gak cocok jadi backend log utama kalau volume sudah jutaan baris per menit, butuh retensi tahunan, atau butuh pencarian teks super cepat -> pindah ke Loki, OpenSearch, atau ClickHouse

akun grafana = admin, 
password = grafanaadmin123

url prometheus : http://127.0.0.1:9090
url grafana : http://127.0.0.1:3000

11. Arsitektur dan exposure stack
    {
        docker compose ps
        ss -lntp | grep -E "9090|3000|9100|8080" (buktiin cuma 9090 & 3000 yg kebuka ke host)
    }
    - port yang kebuka ke host cuma Prometheus (9090) dan Grafana (3000). node-exporter (9100) dan cadvisor (8080) tidak dibuka ke host, prometheus nyampe lewat jaringan internal Docker (bab7-monitoring-net) pakai nama service
    - cAdvisor pakai privileged: true karena butuh akses penuh baca kernel/cgroup/runtime Docker di host. tidak boleh dijalankan di mesin produksi bersama (shared host) atau laptop berisi data sensitif, risiko container escape

12. Validasi rule sebelum dijalankan
    {
        docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
        docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus test rules /etc/prometheus/tests/rules.test.yml
    }
    - promtool check config cuma ngecek sintaks YAML valid (gak ada typo). promtool test rules ngetes logika alert pakai data simulasi. keduanya TIDAK membuktikan target exporter nyala, jaringan lancar, atau notifikasi terkirim
    - kalau eval_time di rules.test.yml diubah jadi 1m, test GAGAL. soalnya TargetDown butuh for: 1m setelah up == 0 (menit ke-1 baru Pending, baru Firing di menit ke-2)

13. Status target dan makna up
    {
        curl -fsS http://127.0.0.1:9090/api/v1/targets | python3 -m json.tool | grep -E "job|health"
        ./scripts/verify-stack.sh
    }
    - up = 1 artinya prometheus berhasil scrape endpoint /metrics target dan dapat respons HTTP 200 OK
    - contoh semua target UP tapi user kena dampak: database aplikasi lambat atau API ngembaliin error 500. metric yang nunjukin: HTTP error rate (5xx) atau request latency

14. Counter dan rate()
    {
        (di prometheus graph)
        node_cpu_seconds_total
        rate(node_cpu_seconds_total[5m])
    }
    - node_cpu_seconds_total itu tipe Counter, angkanya naik terus sejak komputer nyala (grafik nanjak kayak tangga). rate(...[5m]) ngitung rata-rata kenaikan per detik dalam 5 menit terakhir, jadi keliatan fluktuasi beban CPU aslinya
    - sesaat setelah stack nyala, rate(...[5m]) kosong karena rate() butuh minimal 2 titik sampel. baru nyala (<15-30 detik) sampelnya belum cukup

15. Recording rule CPU host
    {
        cat prometheus/rules/recording-rules.yml
        (bandingin di prometheus graph)
        instance:node_cpu_utilisation:ratio_rate5m * 100
        100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100
    }
    - recording rule ngitung rumus berat secara berkala di belakang layar dan nyimpennya jadi metric baru, biar dashboard grafana loadingnya cepat
    - kalau hasil manual vs rule beda dikit: karena beda waktu evaluasi (timestamp). rule dievaluasi tiap 15 detik (evaluation_interval), query manual dievaluasi pas detik tombol Execute ditekan

16. Load test dan denominator CPU
    {
        docker compose --profile load up -d load-generator
        (tunggu 2 menit, amati di grafana/prometheus)
        container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}
        docker compose --profile load stop load-generator && docker compose --profile load rm -f load-generator
    }
    - load-generator dibatasi maksimal 0.50 core (cpus: 0.50), jadi grafiknya mentok sekitar 0.5 core. grafik CPU host naiknya dikit karena pembaginya (denominator) total seluruh core host/VM (misal 4 atau 8 core)
    - buktiin kenaikan CPU host dari load generator: cocokin grafik container:cpu_usage_cores:rate1m (load-generator) dengan instance:node_cpu_utilisation:ratio_rate5m (host). naik turunnya barengan, dan pas load-generator dimatiin CPU host langsung turun

17. Negative test TargetDown
    {
        docker compose stop node-exporter
        (tunggu > 75 detik, cek di prometheus graph)
        ALERTS{alertname="TargetDown"}
        docker compose start node-exporter
    }
    - sebelum 60 detik status alert masih pending (nunggu for: 1m terpenuhi). lewat 75 detik berubah jadi firing. node-exporter dinyalain lagi, alert hilang
    - yang belum terbukti: pengiriman notifikasi eksternal (Alertmanager ke Email/Slack/Telegram), soalnya lab ini cuma ngetes perubahan status alert di dalam Prometheus

18. Provisioning dan akses Grafana
    {
        cat grafana/provisioning/datasources/datasources.yml
        cat grafana/provisioning/dashboards/provider.yml
    }
    - tombol Save di UI grafana ditolak karena di provider.yml diatur allowUiUpdates: false (dan editable: false). tujuannya dashboard dikelola sebagai kode (Configuration-as-Code), gak diubah sembarangan lewat UI. login anonim juga dimatiin (GF_AUTH_ANONYMOUS_ENABLED: "false")
    - panel "No data" padahal query jalan di prometheus, urutan cek: (1) rentang waktu (time picker) pojok kanan atas, (2) koneksi & UID datasource apakah ngarah ke prometheus-bab7, (3) metric/recording rule yang dipanggil sudah punya sampel di rentang waktu itu

19. Cardinality dan storage TSDB
    {
        curl -fsS http://127.0.0.1:9090/api/v1/status/tsdb | python3 -m json.tool | head -n 40
    }
    - metric dengan series terbanyak biasanya dari container_* (cAdvisor), karena tiap container punya puluhan label dan sub-device (CPU core, network interface, disk)
    - label cAdvisor yang dipertahankan: yang stabil dan terbatas, kayak name (nama container) atau image. yang dibuang: label unik/acak yang terus berubah (high cardinality) kayak id (hash container panjang), request_id, atau label lingkungan sementara

20. Integrasi log Bab 6 ke Grafana
    {
        (pastikan bab 6 dan bab 7 sama-sama nyala, jalankan di folder bab-7)
        ./scripts/connect-bab6.sh
        (grafana -> Explore -> datasource "PostgreSQL Logs Bab 6")
        SELECT time AS "time", tag, data ->> 'log' AS log_message
        FROM logs.fluentbit
        WHERE $__timeFilter(time)
        ORDER BY time DESC LIMIT 100;
    }
    - connect-bab6.sh nyambungin container postgres-db bab 6 ke jaringan bab7-monitoring-net dan bikin user grafana_reader yang cuma punya hak SELECT. jadi bisa cocokin lonjakan CPU di bab 7 dengan pesan error di log bab 6 di jam yang sama
    - kalau script gagal "Network Bab 7 belum tersedia": jaringan bab7-monitoring-net belum dibuat karena stack bab 7 belum jalan. benerin: masuk folder bab-7 lalu docker compose up -d dulu

INGAT: matikan bab 6 (docker compose down) dulu sebelum masuk folder pmb-devsecops-lab dan jalanin docker compose up -d --build

login web (http://127.0.0.1:8080) :
    akun = student
    password = StudentLab!2026

21. Tahap A - Baseline transaksi normal
    {
        ./scripts/demo-normal.sh
        (catat Request ID di layar, masukin ke queries/incident-analysis.sql bagian 4, lalu jalankan)
        set -a; source .env; set +a
        docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" < queries/incident-analysis.sql
    }
    - kronologi di log-db: login_success (auth-service) -> registration_submitted (registration-api) -> verification_started -> verification_completed (verification-worker). di app-db status transaksi jadi VERIFIED
    - beda waktu: 
        - event time = waktu asli aplikasi nyetak log (timestamp di dalam JSON log)
        - waktu collector = waktu fluent-bit nerima log dari docker
        - waktu DB = waktu postgres nyimpen baris
        - yang dipakai buat kronologi: EVENT TIME, soalnya waktu collector & DB bisa meleset kalau ada antrean/buffering

22. Tahap B - Failure injection mode timeout
    {
        ./scripts/demo-incident.sh
        (cek hasil di log-db pakai Request ID insiden tadi)
    }
    - tanpa buka kode, di log-db keliatan verification-worker service pertama yang ngeluarin WARN (verification_retry 3 kali) lalu ERROR (dependency_timeout, kode VERIFY-TIMEOUT), sehingga status di app-db jadi FAILED
    - status container Up gak buktiin fungsi bisnis sehat, karena Up cuma ngecek proses utama (PID 1) masih hidup, bukan transaksi berhasil atau koneksi ke dependensi normal

23. Tahap C - Recovery dan transaksi yang gagal
    {
        ./scripts/set-incident.sh none
        ./scripts/demo-normal.sh
        docker compose exec -T app-db psql -U "$APP_DB_ADMIN_USER" -d "$APP_DB_NAME" -c "SELECT public_id, status, attempt, failure_code, request_id FROM registrations ORDER BY submitted_at DESC;"
    }
    - transaksi baru setelah mode none jadi VERIFIED, transaksi insiden lama tetap FAILED. sistem sengaja gk retry otomatis tanpa batas biar gak infinite loop. di produksi pakai Dead-Letter Queue (DLQ) atau manual/scheduled replay
    - risiko kalau FAILED diproses ulang otomatis tanpa idempotensi: data/pemrosesan ganda (pendaftar kedaftar 2x, saldo kepotong 2x) kalau ternyata proses sebelumnya sudah sebagian berhasil sebelum timeout

24. Tahap D - Resilience logging saat log-db mati
    {
        docker compose stop log-db
        ./scripts/demo-normal.sh
        docker compose logs --tail 100 fluent-bit (tunjukin pesan retry & buffering)
        docker compose start log-db
        sleep 5
        (cek log baru sudah masuk ke log-db)
    }
    - deteksi record ganda akibat retry (at-least-once): cek kombinasi (request_id, event, timestamp) yang muncul lebih dari 1x di logs.fluentbit
    - kalau buffer fluent-bit nyampe batas 256 MB: fluent-bit berhenti nerima chunk baru dari input (backpressure nahan stdout container) atau mulai drop log baru sesuai konfigurasi, biar disk host gak penuh total

25. Privasi, kepercayaan, dan kesiapan produksi
    {
        ./scripts/collect-evidence.sh
        ls -la reports/
        cat reports/config-sha256.txt
        (buktiin gak ada nama/email/password di log-db)
        docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" -c "SELECT count(*) FROM logs.fluentbit WHERE data->>'log' ILIKE '%@example.test%';"
    }
    - nama & email gak masuk log karena itu PII (data pribadi). log cukup nyatet user_ref (ID anonim) buat korelasi audit tanpa melanggar privasi
    - request_id dari client gak boleh dipercaya mentah (bisa disuntik karakter berbahaya / log injection). aplikasi validasi formatnya pakai regex (normalize_request_id) di trust boundary, dan bikin UUID baru kalau formatnya gak valid
    - kontrol tambahan sebelum produksi: HTTPS/TLS semua komunikasi antar-service & database, ganti .env pakai Secret Manager (misal Vault) + rotasi password berkala, SESSION_COOKIE_SECURE=True, ganti backend log ke Loki/OpenSearch dengan RBAC dan audit log