# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối (chập tối), mặt đường ướt có phản chiếu ánh đèn nhưng gần như không thấy hạt mưa rơi. Xe buýt CARLA chắn ngang đường phía trước, bánh trước hơi hổng nhẹ trên mặt đường. Một người đi bộ mặc đồ nâu vàng đi ngang ở phía trước thân xe buýt (không bị xe buýt che khuất như mục tiêu S-01). Không có xe con hay phương tiện khác xung quanh, mật độ thấp hơn nhiều so với mức tối đa 40 xe / 20 người.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box ôm sát vật thể. Ngoài ra trong dữ liệu nhãn còn `car #2` bị che hoàn toàn (`vis=0.00`), cần giữ 2 nhãn hiện rõ và lọc bỏ nhãn `vis=0.00` khi train detector 2D.
- Cần cải thiện kịch bản: Đổi vị trí người đi bộ sang bước ra từ phía sau đầu/đuôi xe buýt để tạo đúng ca che khuất nguy hiểm; hạ xe buýt tiếp xúc chuẩn mặt đường; tăng hiệu ứng hạt mưa và bổ sung xe chạy tự do.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Ban đêm, mặt đường ướt phản chiếu đèn, hạt mưa rất mờ. Xe buýt đặt ngang đường nhưng đuôi xe đâm xuyên qua thân cây trên vỉa hè bên trái và bánh sau đè lên mép vỉa hè, đầu xe sát vách tường bên phải. Vẫn cùng một model người đi bộ mặc đồ nâu vàng đi phía trước đầu xe buýt. Không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.94`) bị tán và thân cây che một phần, mask tách được phần cây khá tốt và box ôm sát xe; `person #3` (`vis=1.00`) sát người. Có thể giữ cả hai nhãn.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (collision check) khi spawn xe buýt để tránh đâm xuyên cây và leo lề; thay đổi trang phục/ngoại hình người đi bộ và tăng mật độ xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư ban đêm, mặt đường ướt phản chiếu ánh đèn, không thấy rõ hạt mưa. Xe buýt chắn ngang giữa ngã tư, cùng nhân vật người đi bộ mặc đồ nâu vàng đi ở phía trước thân xe. Không thấy xe con hay người đi bộ nào khác trong khung hình.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box chuẩn xác, không bị sót vật thể nào. Nên giữ nguyên cả hai nhãn.
- Cần cải thiện kịch bản: Bổ sung thêm xe chạy tự do và người đi bộ ở ngã tư cho đúng mật độ S-01; đặt người đi bộ ló ra từ phía sau xe buýt thay vì đi hoàn toàn ở mặt trước; tăng độ rõ của mưa.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Ban đêm, mặt đường ướt bóng, mưa hầu như không thấy rõ. Xe buýt chắn ngang đường, bánh sau chạm và đè lên mép vỉa hè bên trái gần gốc cây tiền cảnh. Người đi bộ áo nâu vàng đi sát bên trái phía trước xe buýt. Phía xa bên phải có một xe con màu đỏ đang rẽ.
- Nhận xét nhãn: `bus #1` (`vis=0.93`), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`) đều có box và mask sát vật thể, rõ ràng. Nên giữ lại toàn bộ 3 nhãn.
- Cần cải thiện kịch bản: Tránh spawn xe buýt đè lên vỉa hè/sát gốc cây; đa dạng hóa model người đi bộ và đặt người băng qua từ sau xe buýt; tăng thêm mật độ xe/người.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Ban đêm, đường ướt phản chiếu đèn, hạt mưa rất mờ. Xe buýt đặt ngang đường nhưng đầu xe lấn sát vào bồn hoa trên vỉa hè bên phải, bánh trước chạm mép vỉa hè. Vẫn cùng nhân vật áo nâu vàng đi phía trước thân xe. Ở góc xa bên phải có một xe màu đỏ rất nhỏ trên nền đường.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. Dưới gầm xe buýt ngay cạnh chân người đi bộ có nhãn `car #4` với `vis=0.01` chỉ là một vệt mảnh dưới gầm xe, gần như không nhận ra bằng mắt thường; cần lọc bỏ `car #4` vì gây nhiễu khi train. Chiếc xe nhỏ màu đỏ ở rất xa bên phải không có nhãn.
- Cần cải thiện kịch bản: Lọc bỏ các nhãn `visibility` quá thấp (`< 0.15`); kiểm tra va chạm để xe buýt không đâm sát bồn hoa/vỉa hè; đổi trang phục người đi bộ.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ban đêm ở đoạn đường cong, mặt đường ướt phản chiếu nhẹ, gần như không thấy mưa rơi. Xe buýt nằm ngang đường, đầu xe sát mép vỉa hè bên phải. Vẫn cùng nhân vật mặc đồ nâu vàng đi phía trước thân xe buýt. Không thấy xe con hay người đi bộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có box và mask ôm sát, chính xác, không bỏ sót đối tượng nào.
- Cần cải thiện kịch bản: Đổi người đi bộ sang vị trí bị xe buýt che một phần hoặc bước ra từ phía sau xe; bổ sung thêm phương tiện chạy tự do và tăng hiệu ứng mưa.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Ban đêm, đường ướt, mưa rất mờ. Xe buýt chắn ngang đường, bánh sau chạm sát mép dải phân cách bên trái. Bên trái có 1 xe con màu xanh đậm đang chạy tới; dưới gầm xe buýt có ánh đèn đỏ hắt xuống từ một xe khác bị che khuất phía sau. Vẫn người đi bộ mặc đồ nâu vàng đi trước xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`) đều sát và chuẩn. Riêng `car #7` dưới gầm xe buýt có `vis=0.18` (chỉ lộ phần gầm và bánh xe lấp ló) là ca che khuất nặng, cần cân nhắc lọc nếu ngưỡng train yêu cầu `visibility >= 0.25`.
- Cần cải thiện kịch bản: Dịch xe con phía sau ra một chút để lộ phần đầu/thân tự nhiên hơn nếu muốn giữ làm ca che khuất; đổi vị trí người đi bộ ra sau/mép xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm đường bộ, ánh sáng đèn hầm sáng rực, mặt đường bóng nhưng không có mưa (do có mái che). Xe buýt đặt ngang chắn kín từ cột trụ bên trái sang tường gạch bên phải, bít gần hết lối đi — sai cả bối cảnh thời tiết mưa lẫn vật lý giao thông của S-01. Người đi bộ vẫn đi phía trước xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. Ngoài ra có `car #2` (`vis=0.03`) chỉ ló một mẩu nhỏ dưới gầm đuôi xe buýt, gần như không thể nhận diện bằng mắt; nên lọc bỏ `car #2`.
- Cần cải thiện kịch bản: Loại trừ các vị trí trong hầm đường bộ khi chọn điểm spawn cho kịch bản đêm mưa ngoài trời; lọc bỏ nhãn `visibility < 0.15`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Ban đêm, mặt đường ướt phản chiếu đèn, hạt mưa không rõ. Xe buýt chắn ngang đường nhưng phần đầu xe leo hẳn lên vỉa hè trước tòa nhà trắng bên phải. Cùng người đi bộ áo nâu vàng đi ngang phía trước xe buýt. Không có xe hay người nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box ôm sát, đầy đủ.
- Cần cải thiện kịch bản: Kiểm tra ranh giới lòng đường (lane waypoint) để bánh xe buýt không leo lên vỉa hè; bổ sung mật độ xe/người và đổi model người đi bộ.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Ban đêm ở đoạn đường cong có vạch kẻ, mặt đường hơi ẩm nhưng không thấy mưa. Xe buýt đặt ngang đường với phần đầu xe lấn qua lề lên bãi cỏ bên phải, bánh trước chạm mép cỏ. Vẫn người đi bộ áo nâu vàng đi phía trước gần bánh sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) mask và box chính xác, không sót nhãn.
- Cần cải thiện kịch bản: Giữ xe buýt nằm gọn trong lòng đường, không đè lên bãi cỏ/vỉa hè; đổi người đi bộ sang đi từ phía sau xe buýt ra và tăng hiệu ứng mưa.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Ban đêm, đường ướt phản chiếu đèn đường, hiệu ứng mưa hầu như không thấy. Xe buýt nằm ngang đường, đầu xe lấn nhẹ sát mép lề cỏ bên phải. Vẫn cùng người đi bộ áo nâu vàng đi ngang phía trước xe buýt. Không có xe hay người nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box ôm sát, chuẩn xác.
- Cần cải thiện kịch bản: Đổi người đi bộ sang vị trí bị xe buýt che một phần hoặc bước từ sau xe ra; tăng mật độ xe/người và hiển thị rõ vệt mưa.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Ban đêm trước tòa nhà nhiều tầng, mặt đường ướt phản chiếu đèn, mưa rất mờ. Xe buýt nằm ngang giữa đường, cùng người đi bộ áo nâu vàng đi ngang trước bánh sau xe buýt. Không có xe con hay người đi bộ khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật thể, không bị sót nhãn.
- Cần cải thiện kịch bản: Bổ sung thêm xe chạy tự do và người đi bộ khác; đa dạng hóa nhân vật người đi bộ và đặt ở phía sau xe buýt để tạo ca che khuất.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Ban đêm có sương nhẹ ở vùng đèn đường phía xa, mặt đường ướt, mưa không rõ. Xe buýt đặt ngang đường với đầu xe đâm sát vào tường đá bên phải, đèn pha rọi thẳng vào tường; phía sau đuôi xe bên trái có 1 xe con ló đầu ra. Người đi bộ áo nâu vàng vẫn đi phía trước xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn. Có 2 nhãn xe con: `car #17` (`vis=0.27`) ló phần đầu ở mép trái đuôi xe buýt (nên giữ làm ca che khuất vừa), còn `car #7` (`vis=0.02`) chỉ thấy một vệt gầm rất mảnh dưới đuôi xe buýt (nên lọc bỏ vì quá nhỏ/khó nhận diện).
- Cần cải thiện kịch bản: Kiểm tra va chạm để đầu xe buýt không đâm sát tường; tạo tình huống người đi bộ cũng ló ra từ sau xe buýt như `car #17`; lọc ngưỡng `visibility` khi xuất nhãn train.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Ban đêm, mặt đường ướt phản chiếu đèn, mưa rất mờ. Xe buýt chắn ngang đường, đuôi xe sát mép vỉa hè bên trái. Người đi bộ áo nâu vàng đi phía trước xe buýt. Bên phải phía trước đường cong có một xe con thể thao màu đỏ đang chạy.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`) đều có box và mask sát vật thể, đầy đủ, nên giữ toàn bộ.
- Cần cải thiện kịch bản: Đổi người đi bộ sang đi từ phía sau xe buýt hoặc bị che khuất một phần; tăng mật độ xe và độ rõ của hạt mưa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Ban đêm, đường ướt bóng, không thấy rõ hạt mưa. Xe buýt chắn ngang đường sát vách tường bên phải, bánh sau đè hẳn lên dải phân cách/vỉa hè bên trái. Người đi bộ áo nâu vàng đi ngang trước đầu xe buýt. Không có xe nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, chính xác.
- Cần cải thiện kịch bản: Kiểm tra ranh giới đường để bánh sau không đè lên dải phân cách; đổi model người đi bộ và đặt ở vị trí khuất sau xe buýt.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ban đêm, đường ướt bóng, mưa rất mờ. Xe buýt nằm ngang đường, đầu xe sát mép vỉa hè bên phải. Có hai người đi bộ: ngoài nhân vật áo nâu vàng đi phía trước đầu xe buýt còn có một phụ nữ mặc áo xanh quần đen đứng trên vỉa hè bên phải gần ghế đá. Không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`) đều có box và mask chính xác, sát vật. Cả 3 nhãn đều tốt, nên giữ.
- Cần cải thiện kịch bản: Cho `person #7` di chuyển chuẩn bị bước xuống đường hoặc xuất hiện từ sau xe buýt để tăng tính tương tác; tăng mật độ xe và hiệu ứng mưa.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Ban đêm, mặt đường ướt, mưa không rõ. Xe buýt nằm ngang đường, đầu xe sát lề bên phải, bánh sau đặt giữa hai làn đường. Vẫn nhân vật áo nâu vàng đi ngang trước thân xe buýt. Không thấy xe hay người nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, không sót nhãn.
- Cần cải thiện kịch bản: Đổi người đi bộ sang phía sau xe buýt để bị che khuất một phần; bổ sung xe chạy tự do trên đường.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Ban đêm, đường ướt phản chiếu nhẹ, mưa rất mờ. Xe buýt chắn ngang đường, bánh sau hơi chạm mép vỉa hè bên trái, đầu xe sát hàng rào gỗ trắng bên phải. Người đi bộ áo nâu vàng đi ở khoảng giữa phía trước xe buýt. Không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask sát vật thể.
- Cần cải thiện kịch bản: Tránh để bánh xe buýt chạm vỉa hè; thay đổi ngoại hình người đi bộ và đặt người băng qua từ sau xe buýt; tăng mật độ xe.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư ban đêm có đèn tín hiệu giao thông (đỏ), mặt đường ướt phản chiếu nhẹ, gần như không thấy hạt mưa. Xe buýt nằm ngang giữa ngã tư; người đi bộ áo nâu vàng đi phía trước thân xe. Không có phương tiện khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box chuẩn xác, đầy đủ.
- Cần cải thiện kịch bản: Thêm xe đang dừng chờ đèn đỏ hoặc xe chạy cắt ngang cho đúng bối cảnh ngã tư và mật độ S-01; đặt người đi bộ khuất sau đầu/đuôi xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Ban đêm dưới gầm cầu vượt, mặt đường ướt nhưng không thấy mưa. Xe buýt chắn ngang đường và phần đầu xe đâm xuyên vào trụ cột cầu bên phải (gương chiếu hậu và góc kính trước xuyên qua thân cột). Người đi bộ áo nâu vàng đi trước đầu xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, box bao cả phần gương ló ra bên phải trụ cột, mask cắt đúng phần bị cột che) và `person #3` (`vis=1.00`) chính xác về mặt hình học, nhưng xe buýt bị lỗi xuyên vật thể nặng.
- Cần cải thiện kịch bản: Kiểm tra va chạm với trụ cầu và vật cản tĩnh khi spawn xe buýt để không xảy ra xuyên vật thể; tăng mật độ xe và mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư ban đêm có cầu vượt phía sau, mặt đường ướt phản chiếu nhẹ, hạt mưa không rõ. Xe buýt nằm ngang đường; phía sau đuôi xe bên trái có 1 xe con màu xanh đen bật đèn pha bị đuôi xe buýt che một phần. Người đi bộ áo nâu vàng đi ngang phía trước đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`) đều sát vật và chính xác. Riêng `car #2` (`vis=0.00`) chỉ là vài pixel nhỏ ló ra sát bánh sau xe buýt, cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ nhãn có `visibility` quá nhỏ (`< 0.15`); đặt người đi bộ ló ra từ phía sau xe buýt tương tự `car #4` để đúng ca nguy hiểm; tăng độ rõ của mưa.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm đường bộ, ánh sáng đèn hầm sáng, mặt đường bóng nhẹ nhưng không có mưa. Xe buýt đặt ngang chắn giữa cột trụ bê tông bên trái và tường gạch bên phải, phần đuôi xe chạm sát vào cột trụ. Người đi bộ áo nâu vàng đi phía trước đầu xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.86` do bị cột trụ bên trái che một phần đuôi xe, mask cắt theo cột chính xác) và `person #3` (`vis=1.00`) sát vật.
- Cần cải thiện kịch bản: Loại trừ vị trí trong hầm khi sinh kịch bản đêm mưa; kiểm tra khoảng cách an toàn với cột trụ; đổi model người đi bộ.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ban đêm, đường ướt phản chiếu đèn, mưa rất mờ. Xe buýt đặt ngang đường, đầu xe lấn hẳn lên vỉa hè trước cửa hàng gạch đỏ bên phải. Người đi bộ áo nâu vàng đi ngang giữa đường phía trước xe buýt. Không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật thể, không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ xe buýt trong lòng đường thay vì leo lên vỉa hè; bổ sung mật độ xe/người và đặt người đi bộ khuất một phần sau xe buýt.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm đường bộ có hàng cột trụ dày đặc, ánh sáng đèn hầm, không có mưa. Xe buýt bị cột trụ bê tông đâm xuyên thẳng qua giữa thân xe, chia thân xe thành hai nửa hai bên cột (lỗi va chạm nặng). Người đi bộ áo nâu vàng đứng ngay sát bóng tối cạnh chân cột trụ nên rất tối.
- Nhận xét nhãn: `bus #1` (`vis=0.66`, box bao cả hai nửa xe bị cột cắt ngang, mask tách đúng hai phần nhìn thấy) và `person #3` (`vis=1.00`) đúng về mặt mask, nhưng khung cảnh bị lỗi vật lý nghiêm trọng.
- Cần cải thiện kịch bản: Tuyệt đối loại bỏ các vị trí spawn trong hầm hoặc va chạm cột trụ; thêm kiểm tra collision trước khi chụp frame.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đêm tối hơn hẳn các ảnh khác, có vạch kẻ người đi bộ qua đường, mặt đường ướt phản chiếu đèn pha, mưa nhẹ. Xe buýt nằm ngang phía trước vạch kẻ đường; bên phải đầu xe buýt có 1 xe con màu đỏ bị che một nửa. Người đi bộ áo nâu vàng đi trên vạch qua đường phía trước xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`) đều chuẩn xác. Riêng `car #2` (`vis=0.00`) chỉ là 1 chấm pixel nhỏ sát bánh sau xe buýt, cần lọc bỏ.
- Cần cải thiện kịch bản: Bối cảnh vạch qua đường và ánh sáng tối khá sát kịch bản S-01, nhưng cần lọc bỏ `car #2` (`vis=0.00`), tăng hiệu ứng mưa và cho người đi bộ xuất hiện từ phía sau xe buýt.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Ban đêm dưới gầm cầu vượt bằng sắt, đường ướt phản chiếu ánh đèn nhưng mưa không rõ. Xe buýt nằm ngang đường, đầu xe sát mép vỉa hè bên phải. Người đi bộ áo nâu vàng đi ngang trước thân xe buýt. Phía rất xa bên trái dưới gầm cầu có một xe con rất nhỏ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn xác. Riêng `car #4` (`vis=1.00`) ở tít đằng xa chỉ là một vệt rất nhỏ (dưới ~20 px), khó nhận diện làm mẫu train chất lượng nên cân nhắc lọc theo kích thước box tối thiểu.
- Cần cải thiện kịch bản: Lọc bỏ box quá nhỏ ở khoảng cách quá xa; đặt người đi bộ khuất một phần sau xe buýt; thêm phương tiện ở cự ly trung bình.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ban đêm, đường ướt bóng nhưng rất tối ở phía bên trái; phần đuôi xe buýt đâm xuyên hẳn vào vách tường tối bên trái, còn đầu xe chạm sát bờ tường bên phải. Người đi bộ áo nâu vàng đứng ngay mép bóng tối sát đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.80` do bị vách tường che mất phần đuôi) và `person #3` (`vis=1.00`) có mask/box bám sát phần nhìn thấy, nhưng khung cảnh lỗi va chạm tường nghiêm trọng.
- Cần cải thiện kịch bản: Kiểm tra va chạm với tường/vật cản hai bên đường trước khi spawn xe buýt; tránh các đoạn đường quá hẹp không đủ bề rộng cho xe buýt quay ngang.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Ban đêm, đường ướt phản chiếu đèn, mưa rất mờ. Xe buýt nằm ngang giữa đường, đầu xe sát mép vỉa hè bên phải. Có hai người đi bộ: ngoài nhân vật áo nâu vàng đi phía trước đầu xe buýt còn có một người đàn ông mặc áo sơ mi caro đứng quay lưng trên vỉa hè bên phải. Không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`) đều có box và mask sát vật, chính xác.
- Cần cải thiện kịch bản: Cho thêm người đi bộ di chuyển xuống lòng đường hoặc xuất hiện từ sau xe buýt; tăng mật độ xe cộ và làm rõ hiệu ứng mưa.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư ban đêm có đèn tín hiệu giao thông, mặt đường ướt nhưng không thấy rõ hạt mưa. Xe buýt nằm ngang đường, đầu xe sát trụ đèn tín hiệu và lấn nhẹ mép vỉa hè bên phải. Vẫn người đi bộ áo nâu vàng đi phía trước thân xe buýt. Không thấy xe nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) mask và box sát vật thể, đầy đủ.
- Cần cải thiện kịch bản: Bổ sung xe cộ đang lưu thông tại ngã tư cho đúng mật độ S-01; đặt người đi bộ bước từ phía sau xe buýt ra thay vì đi hoàn toàn phía trước.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Ban đêm, mặt đường ướt bóng, mưa không rõ. Xe buýt chắn ngang đường với phần đầu xe đâm sát tường đá bên phải, đèn pha rọi thẳng vào tường. Người đi bộ áo nâu vàng đi ngang phía trước đầu xe buýt. Phía sau đuôi xe buýt có lấp ló một phần gầm và bánh xe con màu đen.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật. Có thêm `car #2` (`vis=0.09`) chỉ lộ phần gầm và lốp dưới đuôi xe buýt — độ che khuất quá cao, gần như không nhận dạng được hình dáng xe, nên lọc bỏ khi train detector 2D.
- Cần cải thiện kịch bản: Kiểm tra va chạm tường khi đặt xe buýt; lọc bỏ nhãn `visibility < 0.15`; đổi model và vị trí người đi bộ sang phía sau xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Đặt xe buýt thiếu kiểm tra va chạm và sai ý đồ che khuất:** Xe buýt thường xuyên đâm xuyên cây (`097fbf54`), xuyên trụ cầu/cột hầm (`a126bc19`, `ba18d40f`), đâm vào tường (`659549ba`, `dc597ecd`, `f49a4e3a`) hoặc leo lên vỉa hè/bãi cỏ; một số ảnh lại spawn trong hầm đường bộ (`40394169`, `aa16401a`, `ba18d40f`) không phù hợp kịch bản trời mưa. Đồng thời người đi bộ luôn đi **phía trước** thân xe buýt (`vis=1.00`) thay vì bị xe buýt che khuất một phần rồi mới ló ra.
  2. **Lặp lại nhân vật và mật độ giao thông quá thưa:** Hầu hết 30 ảnh đều dùng đúng một model người đi bộ mặc đồ nâu vàng với cùng dáng đi, phần lớn khung hình chỉ có 1 xe buýt + 1 người, rất ít xe con/người khác (khác xa mức tối đa 40 xe, 20 người của S-01).
  3. **Hiệu ứng mưa yếu và nhiễu nhãn `visibility` cực thấp:** Mặt đường có bóng ướt nhưng gần như không thấy hạt mưa rơi trong không khí; về nhãn, có nhiều nhãn `car` bị che gần như hoàn toàn (`vis=0.00–0.09` dưới gầm xe buýt như `0043cbf5`, `2b359456`, `40394169`, `659549ba`, `a3cc7d29`, `cac46a37`, `f49a4e3a`) hoặc quá nhỏ ở rất xa (`d5f2d73a`).
- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là trẻ em) bị che khuất một phần và bất ngờ bước ra từ **phía sau** hoặc **mép đầu/đuôi** xe buýt đang đỗ.
  - Mưa to có vệt mưa rõ, nước bắn, đèn xe lóa trên mặt đường ướt hoặc sương mù dày làm giảm tầm nhìn thực sự.
  - Bối cảnh đường phố Việt Nam: ngõ hẹp nhiều xe đỗ, xe máy/người đi xe hai bánh, giờ tan tầm đông đúc với nhiều loại xe và nhiều người đi bộ đa dạng trang phục/độ tuổi.
- Đề xuất kịch bản cho lần chạy sau:
  - Giữ Town03 nhưng **loại trừ vùng hầm đường bộ**, bật **collision check** với tường/cột/cây/vỉa hè trước khi chụp frame và hạ xe sát mặt đường.
  - Đặt người đi bộ ở **phía sau** xe buýt (sao cho `visibility` nằm trong khoảng `0.25–0.70`) và random đa dạng blueprint người đi bộ (tuổi tác, trang phục, hướng đi).
  - Tăng mật độ xe chạy tự do lên khoảng `25–40` xe và `10–20` người đi bộ; tăng `precipitation` lên `70–90` và `fog_density` lên `25–40` để thấy rõ mưa/sương; khi xuất nhãn train 2D thì lọc bỏ các box có `visibility < 0.15` hoặc kích thước `< 20×20 px`.
