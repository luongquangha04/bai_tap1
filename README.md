# bai_tap1
TÌM HIỂU CÁC PHƯƠNG PHÁP MÃ HOÁ CỔ ĐIỂN
Caesar
Affine 
Hoán vị
Vigenère
Playfair
Với mỗi phương pháp, hãy tìm hiểu:  Tên gọi Thuật toán mã hoá, thuật toán giải mã Không gian khóa Cách phá mã (mà không cần khoá) Cài đặt thuật toán mã hoá và giải mã bằng code C++ và bằng html+css+javascript
# bai lam
Caesar cipher (Dịch chuyển)
Tên

Caesar cipher (mã Caesar, shift cipher)

Thuật toán

Mã hoá: Với khóa k (0 ≤ k ≤ 25), ký tự chữ hoa P → C = (P + k) mod 26.

Giải mã: P = (C - k) mod 26.

Không gian khoá

26 khả năng (0..25).

Cách phá (không cần khoá)

Brute force: thử tất cả 26 dịch và chọn kết quả có nghĩa (hoặc dựa trên tần suất chữ).
<img width="1918" height="942" alt="image" src="https://github.com/user-attachments/assets/0ef3c9b4-fba0-4277-adec-d119dd3eaffd" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e55dae98-beb7-43c3-a5fa-cbc7d002b91b" />


Affine cipher (Tuyến tính)
Tên

Affine cipher

Thuật toán

Bảng chữ A..Z (m = 26). Khóa gồm a và b where gcd(a,26)=1.

Mã hoá: C = (a*P + b) mod 26.

Giải mã: cần a_inv (nghịch đảo modulo 26), P = a_inv * (C - b) mod 26.

Không gian khoá

Số a khả dụng là φ(26)=12 (a ∈ {1,3,5,7,9,11,15,17,19,21,23,25}), b ∈ 0..25 → 12 * 26 = 312 khả năng.

Cách phá

Brute force: thử 312 cặp (a,b) → kiểm tra kết quả ngôn ngữ.

Phân tích tần suất: vì biến đổi tuyến tính, tần suất duy trì trật tự nên có thể khôi phục a và b từ các cặp ánh xạ chữ thường nhất.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2d87f6ce-e230-43c4-aeee-900b636ab398" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b56dc972-b6a6-497e-b914-2e773a80f53a" />


Hoán vị (Permutation cipher / Transposition - mã hoán vị)
Tên

Permutation cipher (còn gọi transposition/block permutation) — mã hoán vị vị trí.

Thuật toán

Chia plaintext thành khối kích thước n. Khóa là một hoán vị π của {0..n-1}.

Mã hoá: trong mỗi khối, ký tự vị trí i chuyển về vị trí π(i).

Giải mã: dùng hoán vị nghịch đảo π^{-1}.

Ví dụ: n=4, π = [2,0,3,1] → block "ABCD" → "C A D B" = "CADB".

Không gian khoá

Số hoán vị n! (rất lớn khi n tăng). Nếu n nhỏ (ví dụ n=4, 4! = 24), dễ brute-force; nếu n=10 thì 10! ≈ 3.6M.

Cách phá

Brute-force hoán vị nếu n nhỏ.

Phân tích cấu trúc: tần suất bigram/trigram, hoặc nếu có plaintext một số đoạn (known-plaintext).

Kỹ thuật hill-climbing dùng hàm mục tiêu (score ngôn ngữ), tìm hoán vị tốt nhất.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fb41ffcf-f469-4ec8-b326-51c707da6a91" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9b78e02f-0779-4c18-91a9-2cdb48e0c45c" />

Vigenère cipher
Tên

Vigenère cipher (chuỗi các Caesar theo khóa lặp)

Thuật toán

Khóa K là chuỗi ký tự k0..k_{m-1}. Với plaintext P, mã hoá theo: C_i = (P_i + K_{i mod m}) mod 26 (chuyển ký tự khóa thành số 0..25).

Giải mã: P_i = (C_i - K_{i mod m}) mod 26.

Không gian khoá

Nếu khóa dài m: 26^m khả năng. (Khi khóa ngắn, không gian nhỏ hơn nhiều.)

Cách phá (không cần khoá)

Kasiski examination: tìm khoảng cách giữa các lặp chuỗi để phỏng đoán độ dài khóa m.

Friedman test: dùng Index of Coincidence để ước tính m.

Khi biết m, chia ciphertext thành m chuỗi mỗi chuỗi một Caesar → giải mỗi chuỗi theo phân tích tần suất (brute-force 26 cho từng chuỗi).

Cribs / known-plaintext và phân tích thống kê còn áp dụng.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5b55d511-2b63-4b34-a2a8-deb05c4c6fed" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/14c1b06c-c056-41dd-8f97-f94a129ba0db" />



Playfair cipher
Tên

Playfair cipher

Ý tưởng/Thuật toán

Bảng 5x5 (khóa là một chuỗi dùng để điền bảng 25 chữ cái; thường hợp nhất J vào I).

Xử lý plaintext theo digraphs (cặp 2 ký tự). Nếu hai chữ giống nhau trong một cặp, chèn ký tự filler (thường 'X') vào giữa. Nếu độ dài lẻ, thêm filler cuối.

Mã hoá cho digraph (A,B):

Nếu A và B ở cùng hàng: thay mỗi chữ bằng chữ bên phải (wrap-around).

Nếu cùng cột: thay bằng chữ bên dưới.

Ngược lại: mỗi chữ thay bằng chữ ở cùng hàng nhưng cột khác (hình chữ nhật) — khóa ô giao nhau.

Giải mã: tương tự với trái/trên thay vì phải/dưới.

Không gian khoá

Số hoán vị của 25 ký tự => 25! (rất lớn). Tuy nhiên nhiều khóa tạo cùng bảng nếu xử lý J/I khác nhau.

Cách phá

Phân tích digraph: tần suất digraph, tìm crib (đoạn biết trước).

Brute-force không thực tế. Thường dùng phương pháp heuristic / hill-climbing để tìm bảng 5x5 tốt nhất dựa trên scoring (n-gram scoring).

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e446d08e-1710-4879-9608-97fcb9ab4238" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/172c9d79-f205-4296-9468-542fca957cbc" />

