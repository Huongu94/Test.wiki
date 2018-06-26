## I. Bảng doanh thu 
_1. Filter time_

* Các mức time cần lọc : 
    - Hôm nay 
    - Hôm qua
    - 7 ngày trước
    - Tuần trước
    - Tháng trước 
    - Tùy chỉnh : 
        - User tùy phép chỉnh time bắt đầu , kết thúc theo nhu cầu. 
* Cho phép so sánh với time mong muốn( khi user click chọn so sánh thì biểu đồ sẽ hiển thị các đường số liệu của thời gian hiện tại và time so sánh)
    - Kỳ trước 
    - Năm trước 
    - Time tự chọn
* Vị trí khung time : 
   - Với biểu đồ view : Hiển thị góc trái bên dưới màn hình
   - Với biểu đồ chi tiết : Hiển thị góc phải ( trái cũng được )

## II. Bảng các giao giao dịch 
 - Mỗi bảng giao dịch thường show khoảng 15-20 item. Có button seemore để user chọn show thêm.
**_1. Search_**

 - Vị trí : Hiển thị ô search phía trên bên phải.
 - Các trường cho phép search : 
     - Search theo ID (số, số +chữ ...)
     - Search theo tên 
     - Search theo tên chức năng 
     - Search theo trạng thái
     - ....
- Hiển thị search : 
   - Khi click vào ô search thì con trỏ cần chỉ đầu ô
   - Nhập text vào ô search thì hiện text Hủy để hủy thao tác search, hiện icon x để xóa text.
   
**_2. Sort hiển thị_**
 - Cho phép user lọc các item mong muốn để hiển thị ra ngoài 
 - Các trường sort : 

     *1. Với bảng giao dịch Doanh thu chung* 
    - Sort theo các hạng mục : 
        - Sort theo hình thức : 
            - Bank(ATM, VISA,B2B)
            - Thẻ
            - Ví(E2E)
            - Apple
            - Google
            - Tiền mặt
        - Sort theo trạng thái giao dịch :
            - Done
            - Processing
            - Pending
            - Fail
        
     *2. Với bảng giao dịch Bank *
    - Sort theo các hạng mục :
        - Sort theo hình thức : 
            - ATM : phân theo ngân hàng : 
                - Tech
                - vietcom
                - agribank
                - ...
            - Visa 
            
            - B2B 
    - Sort theo trạng thái giao dịch:
        - Done
        - Processing
        - Pending
        - Fail
     
     *3. Với bảng giao dịch Ví*
    - Sort theo hình thức : 
        - B2B :
            - Tech 
            - vietcom
            - ...
        - E2E :
            - Ví nào : momo...
        -   Cash
    - Sort theo chức năng : 
    - Sort theo trạng thái giao dịch : 
        - Done
        - Processing
        - Pending
        - Fail
     *4. Với bảng giao dịch Thẻ*
    - Sort theo loại thẻ : 
        - AC  : 
            - Mệnh giá thẻ : 50,100....
        - Vcoin: 
            - Mệnh giá thẻ : 
        - Gate 
        ....
    - Sort theo trạng thái giao dịch
    
     *5. Với bảng giao dịch AC( sản phẩm)*
    - Sort theo đại lí/ nhà phân phối :
        - Gamota
        - VTC 
        - .....
    - Sort theo giá trị thẻ : 
         - 50
         - 100
         ...
    - Sort theo trạng thái giao dịch : 
        - Done
        - processing 
        - Pending
        - Fail
        
     *6. Với bảng giao dịch Game(sản phẩm)*
      - Sort theo Game :
          - Ỷ Thien 
         - Tru tiên 
         - Anh hùng xạ điêu 
         ...
    - Sort theo hình thứ nạp game : 
         - Bank : 
             - ATM/ BANKING : 
                  - tech 
                  - vietcom 
                  - .... 
               
            - Thẻ tín dụng/ visa
        - Thẻ  : 
            - AC 
            - VCOIN.
            - Gate 
            - 
        - Ví  Appota:
            - TK chính
            - tk Phụ
        - Ví momo
        - B2B
    - Sort theo kênh nạp game :
        - Nạp qua Ví appota
        - Nạp  qua cổng gamehub
        ...
    - Sort theo trạng thái giao dịch : (như trên)
     *7. Với bảng giao dịch VÍ(sản phẩm)*
    - Sort theo chức năng : 
         - Nạp ví
         - Nạp game
          - Mua spin 
          ....
    - Sort theo hình thức giao dịch : 
        - ATM/BANKING
        - TK VÍ (chính, km, tk tạm ứng)
        - Thẻ 
        - Visa
        - B2B
        - Cash
        - E2E

## III. Bảng top

- Hiển thị top xếp hạng các  chức năng. 
- Mỗi bảng top thường hiển thị 5 item đầu. 
- Có nút seemore cho phép user  chọn show ra toàn bộ bảng xếp hạng ( từ 1 cho đến cuối) - user scroll bảng để xem các item.

## IV. Biểu đồ so sánh % doanh thu 
 - Biểu đồ tròn hiển thị % các item chiếm so với tổng
 - Yêu cầu : 
     - Mỗi item hiển thị 1 màu 
     - Khi di chuột vào mỗi item thì hiển thị các chỉ số của item đó : 
        -  tên item
        - doanh thu 
        - % chiếm