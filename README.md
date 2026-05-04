# Reflection

Berikut refleksi singkat berdasarkan implementasi gRPC pada tutorial.

1. **What are the key differences between unary ,server streaming, and bi-directional streaming
RPC (Remote Procedure Call) methods, and in what scenarios would each be most suitable?**  
Unary adalah satu request satu response yang cocok untuk operasi sederhana seperti pembayaran sekali; server streaming mengirim banyak response dari satu request untuk data berkala seperti riwayat transaksi; sedangkan bi-directional streaming memungkinkan client dan server saling mengirim stream secara paralel sehingga ideal untuk chat real-time.

2. **What are the potential security considerations involved in implementing a gRPC service in Rust, particularly regarding authentication, authorization, and data encryption?**
Keamanan perlu mencakup autentikasi dan otorisasi (JWT/OAuth2 atau mTLS) yang diverifikasi pada setiap request, enkripsi melalui TLS/HTTPS, serta pembatasan akses dan audit log pada endpoint sensitif agar aktivitas bisa ditelusuri.

3. **What are the potential challenges or issues that may arise when handling bidirectional
streaming in Rust gRPC, especially in scenarios like chat applications?** 
Tantangan utamanya adalah manajemen koneksi panjang, pengendalian backpressure dan concurrency, pemulihan saat stream terputus, serta sinkronisasi state seperti presence, typing, dan urutan pesan agar percakapan konsisten.

4. **What are the advantages and disadvantages of using the tokio_stream::wrappers::ReceiverStream for streaming responses in Rust gRPC services?** 
`ReceiverStream` memudahkan konversi `mpsc::Receiver` menjadi stream yang kompatibel dengan Tokio/gRPC, namun buffer yang terbatas dapat menyebabkan lag atau drop bila producer lebih cepat dari consumer sehingga perlu pengaturan ukuran kanal dan strategi backpressure.

5. **In what ways could the Rust gRPC code be structured to facilitate code reuse and modularity,
promoting maintainability and extensibility over time?** 
Kode lebih terawat bila setiap layanan dipisah ke modul/file tersendiri, logika bisnis ditempatkan di layer service terpisah dari transport gRPC, dan dependency seperti DB/cache/payment gateway diakses lewat trait untuk memudahkan testing dan penggantian.

6. **In the MyPaymentService implementation, what additional steps might be necessary to handle more complex payment processing logic** Implementasi yang realistis perlu validasi input (amount, user_id), integrasi payment gateway dan database transaksi, serta mekanisme retry, idempotency key, logging, dan monitoring demi konsistensi serta observabilitas.

7. **What impact does the adoption of gRPC as a communication protocol have on the overall architecture and design of distributed systems ,particularly in terms of interoperability with
other technologies and platforms?**
gRPC mendorong kontrak API yang kuat dan komunikasi biner yang efisien, tetap interoperabel lintas bahasa via protobuf, tetapi membutuhkan tooling tambahan untuk build proto dan kadang gateway jika perlu kompatibilitas REST.

8. **What are the advantages and disadvantages of using HTTP/2, the underlying protocol for gRPC, compared to HTTP/1.1 or HTTP/1.1 with WebSocket for REST APIs?** 
HTTP/2 memberikan multiplexing dan kompresi header yang efisien untuk banyak request/stream, HTTP/1.1 lebih sederhana tetapi kurang optimal, sementara WebSocket mendukung realtime namun gRPC menawarkan kontrak dan ekosistem tooling yang lebih konsisten.

9. **How does the request-response model of REST APIs contrast with the bidirectional streaming capabilities of gRPC in terms of real-time communication and responsiveness?** 
REST cocok untuk pola request-response stateless, sedangkan gRPC bidirectional memungkinkan komunikasi dua arah tanpa polling sehingga lebih responsif untuk realtime dan mengurangi overhead jaringan.

10. **What are the implications of the schema-based approach of gRPC, using Protocol Buffers, compared to the more flexible, schema-less nature of JSON in REST API payloads?** 
Protobuf bersifat schema-based yang ketat, efisien, dan aman untuk versioning, sementara JSON lebih fleksibel dan mudah dibaca manusia tetapi rawan inkonsistensi schema serta umumnya lebih besar ukuran payload.
