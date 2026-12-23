# CO3133 - Học sâu và ứng dụng: Mock Exams A & B

Ho Chi Minh University of Technology (HCMUT)

Đáp án: [CO3133_Mock_Exams_Answer_Key.md](CO3133_Mock_Exams_Answer_Key.md)

## Mock Exam A

- **Thời lượng gợi ý:** 45 phút
- **Số câu:** 30 câu trắc nghiệm
- **Hướng dẫn:** Mỗi câu chọn một đáp án đúng nhất.
- **Tài liệu:** Theo quy định của giảng viên khi tổ chức mock exam.

### Câu 1 (L.O.2.1)

Một bài toán dự đoán xác suất khách hàng rời dịch vụ dùng một đầu ra logit duy nhất cho mỗi mẫu. Thiết lập nào phù hợp nhất?

- **A.** Sigmoid rồi `CrossEntropyLoss` với target số nguyên.
- **B.** `BCEWithLogitsLoss` với target float có cùng shape với logit.
- **C.** Softmax trên một logit rồi `MSELoss`.
- **D.** `CrossEntropyLoss` với target one-hot dạng (N,1).

### Câu 2 (L.O.1.2)

Dữ liệu cảm biến được thu theo từng ngày và mục tiêu là dự đoán ngày kế tiếp. Cách chia tập nào hợp lý nhất?

- **A.** Trộn ngẫu nhiên toàn bộ rồi chia 80/10/10.
- **B.** Cho dữ liệu tương lai vào train để tăng độ phủ.
- **C.** Giữ thứ tự thời gian: quá khứ cho train, giai đoạn sau cho validation, giai đoạn cuối cho test.
- **D.** Chỉ cần một tập train vì dữ liệu có thứ tự.

### Câu 3 (L.O.1.2)

Một bộ phân loại phát hiện lỗi hiếm có accuracy 99%, nhưng lớp lỗi chỉ chiếm 0.5%. Thước đo nào nên được xem thêm để hiểu hiệu năng lớp lỗi?

- **A.** Precision, recall và F1 của lớp lỗi.
- **B.** Chỉ training loss.
- **C.** Số tham số mô hình.
- **D.** Learning rate cuối cùng.

### Câu 4 (L.O.3.1)

Training loss tiếp tục giảm nhưng validation loss bắt đầu tăng sau epoch 30. Phản ứng hợp lý nhất là gì?

- **A.** Tăng số tầng ngay lập tức.
- **B.** Dùng early stopping/regularization và chọn checkpoint trước khi validation xấu đi.
- **C.** Đánh giá trực tiếp trên test sau mỗi epoch.
- **D.** Tắt shuffle để training loss giảm nhanh hơn.

### Câu 5 (L.O.3.1)

Một nhóm chuẩn hóa đặc trưng rồi mới chia train/validation. Vấn đề chính là gì?

- **A.** Batch size sẽ bị thay đổi.
- **B.** Có thể rò thông tin vì thống kê chuẩn hóa đã nhìn toàn bộ dữ liệu.
- **C.** Mô hình không còn khả vi.
- **D.** Optimizer không thể dùng momentum.

### Câu 6 (L.O.2.1)

Một MLP có `Linear(20, 50)` rồi `Linear(50, 4)`, bỏ qua bias. Tổng số tham số là bao nhiêu?

- **A.** 1,000
- **B.** 1,200
- **C.** 1,400
- **D.** 2,700

### Câu 7 (L.O.2.2)

Validation có ba batch kích thước 64, 64 và 12. loss của từng batch là mean loss. Cách tính loss trung bình theo mẫu nào đúng?

- **A.** (L1+L2+L3)/3
- **B.** (64L1+64L2+12L3)/(64+64+12)
- **C.** Chỉ lấy L1 và L2
- **D.** L3/12 rồi cộng với L1 và L2

### Câu 8 (L.O.1.2)

Dropout được dùng trong một MLP. Phát biểu nào đúng?

- **A.** Dropout bỏ ngẫu nhiên activation khi train và được tắt khi eval.
- **B.** Dropout chỉ hoạt động ở eval.
- **C.** Dropout xóa vĩnh viễn trọng số đã học.
- **D.** Dropout thay thế hoàn toàn weight decay.

### Câu 9 (L.O.2.1)

Với Conv2d có kernel=3, stride=2, padding=1, input không gian 64×64. Kích thước không gian đầu ra là gì?

- **A.** 64×64
- **B.** 63×63
- **C.** 32×32
- **D.** 31×31

### Câu 10 (L.O.2.1)

Lớp `Conv2d(16, 32, kernel_size=3, bias=False)` có bao nhiêu tham số?

- **A.** 4,608
- **B.** 9,216
- **C.** 13,824
- **D.** 18,432

### Câu 11 (L.O.3.1)

Một khối depthwise 3×3 trên 64 kênh theo sau bởi pointwise 1×1 tạo 128 kênh. Ý nghĩa chính của thiết kế này là gì?

- **A.** Loại bỏ hoàn toàn phi tuyến.
- **B.** Tách lọc không gian theo từng kênh khỏi trộn kênh để giảm chi phí.
- **C.** Luôn tạo receptive field lớn hơn dilation.
- **D.** Bắt buộc output có cùng số kênh với input.

### Câu 12 (L.O.3.1)

Giữ kernel 3×3 nhưng tăng dilation từ 1 lên 2 sẽ làm gì?

- **A.** Giảm số kênh đầu ra.
- **B.** Mở rộng receptive field hiệu dụng mà không tăng số trọng số kernel.
- **C.** Biến convolution thành pooling.
- **D.** Luôn giảm kích thước ảnh còn một nửa.

### Câu 13 (L.O.2.1)

Đoạn mã `nn.ConvTranspose2d(128, 64, kernel_size=4, stride=2, padding=1)` thường được dùng với mục đích nào?

- **A.** Downsample đặc trưng.
- **B.** Upsample có tham số học.
- **C.** Chuẩn hóa theo kênh.
- **D.** Tính attention.

### Câu 14 (L.O.1.2)

BatchNorm và LayerNorm khác nhau quan trọng ở điểm nào?

- **A.** BatchNorm dùng thống kê batch/chạy, còn LayerNorm chuẩn hóa trong đặc trưng của từng mẫu.
- **B.** LayerNorm chỉ dùng cho ảnh.
- **C.** BatchNorm không có tham số học.
- **D.** LayerNorm cần batch rất lớn mới chạy được.

### Câu 15 (L.O.3.1)

Trong ResNet, shortcut identity giúp ích trực tiếp nhất ở điểm nào?

- **A.** Tăng kích thước ảnh.
- **B.** Tạo đường truyền gradient/thông tin ngắn hơn qua nhiều lớp.
- **C.** Thay toàn bộ convolution bằng attention.
- **D.** Đảm bảo không bao giờ overfit.

### Câu 16 (L.O.3.3)

Khi fine-tune CNN pretrained trên tập nhỏ, chiến lược ban đầu hợp lý là gì?

- **A.** Khởi tạo ngẫu nhiên toàn bộ mạng và bỏ pretrained weights.
- **B.** Đóng băng phần lớn backbone, train head rồi mở dần các tầng nếu cần.
- **C.** Dùng test để chọn số tầng mở.
- **D.** Luôn tăng learning rate cho backbone cao hơn head 100 lần.

### Câu 17 (L.O.2.1)

Một batch chuỗi có shape (B=16, T=40, D=12). Với RNN `batch_first=True`, hidden size H=64, output theo mọi timestep có shape nào?

- **A.** (16, 40, 64)
- **B.** (40, 16, 64)
- **C.** (16, 64)
- **D.** (40, 12, 64)

### Câu 18 (L.O.1.2)

Trong LSTM, cổng nào quyết định phần nào của cell state cũ được giữ lại?

- **A.** Input gate
- **B.** Forget gate
- **C.** Output gate
- **D.** Projection gate

### Câu 19 (L.O.2.2)

Gradient norm tăng rất lớn khi BPTT trên chuỗi dài. Thao tác thực dụng nào thường được dùng?

- **A.** Gradient clipping
- **B.** Bỏ loss
- **C.** Đổi target thành one-hot
- **D.** Tắt hidden state

### Câu 20 (L.O.2.2)

Một batch có các chuỗi dài khác nhau và đã được padding. Attention/RNN loss nên biết vị trí padding bằng cách nào?

- **A.** Đổi padding thành class 0 và tính như bình thường.
- **B.** Dùng mask/length để bỏ qua vị trí không hợp lệ.
- **C.** Random shuffle các timestep.
- **D.** Tăng hidden size.

### Câu 21 (L.O.2.1)

Với Q có shape (B, H, Tq, Dh) và K có shape (B, H, Tk, Dh), ma trận score `Q @ K.transpose(-2,-1)` có shape gì?

- **A.** (B,H,Tq,Tk)
- **B.** (B,H,Dh,Dh)
- **C.** (B,Tq,H,Tk)
- **D.** (B,H,Tk,Tq,Dh)

### Câu 22 (L.O.1.2)

Trong decoder tự hồi quy, causal mask có chức năng gì?

- **A.** Ngăn token hiện tại nhìn các token tương lai.
- **B.** Ngăn token nhìn chính nó.
- **C.** Giảm số lớp encoder.
- **D.** Chuẩn hóa embedding về norm 1.

### Câu 23 (L.O.3.1)

Nếu bỏ mọi positional information khỏi Transformer xử lý câu, rủi ro chính là gì?

- **A.** Model không còn biết thứ tự vị trí chỉ từ self-attention.
- **B.** Softmax không còn khả vi.
- **C.** Q,K,V không thể có cùng chiều.
- **D.** Embedding sẽ luôn bằng 0.

### Câu 24 (L.O.2.1)

Một Transformer có d_model=384 và 6 head bằng nhau. d_head là bao nhiêu?

- **A.** 32
- **B.** 48
- **C.** 64
- **D.** 96

### Câu 25 (L.O.3.3)

Bài toán cần biểu diễn token dựa trên cả ngữ cảnh trái và phải, không cần sinh tuần tự. Họ Transformer nào phù hợp nhất?

- **A.** Decoder-only causal
- **B.** Encoder bidirectional
- **C.** Diffusion model
- **D.** GAN

### Câu 26 (L.O.2.1)

ViT nhận ảnh 224×224 với patch 16×16, không xét CLS token. Có bao nhiêu patch token?

- **A.** 14
- **B.** 28
- **C.** 196
- **D.** 256

### Câu 27 (L.O.1.2)

Trong LoRA, cập nhật một ma trận W thường được biểu diễn dưới dạng nào?

- **A.** W được thay bằng ma trận ngẫu nhiên.
- **B.** ΔW = BA với rank nhỏ.
- **C.** Chỉ cập nhật bias của W.
- **D.** W luôn bị lượng tử hóa về 1 bit.

### Câu 28 (L.O.3.1)

Trong U-Net, skip connection từ encoder sang decoder chủ yếu giúp gì?

- **A.** Khôi phục chi tiết không gian bị mất khi downsample.
- **B.** Thay thế toàn bộ loss.
- **C.** Giảm số lớp về 1.
- **D.** Biến segmentation thành classification.

### Câu 29 (L.O.2.1)

Bài semantic segmentation 5 lớp dùng `CrossEntropyLoss`. Logits và target nên có shape điển hình nào?

- **A.** logits (B,5,H,W), target (B,H,W) kiểu class index.
- **B.** logits (B,H,W), target (B,5,H,W) float bắt buộc.
- **C.** logits (5,B,H,W), target (H,W).
- **D.** logits (B,1), target (B,H,W).

### Câu 30 (L.O.1.2)

Hai mask có overlap tốt nhưng một vài điểm biên lệch rất xa. Metric nào nhạy trực tiếp với lỗi biên cực đoan hơn Dice?

- **A.** Accuracy ảnh
- **B.** Hausdorff distance
- **C.** Training loss
- **D.** Top-5 accuracy

## Mock Exam B

- **Thời lượng gợi ý:** 45 phút
- **Số câu:** 30 câu trắc nghiệm
- **Hướng dẫn:** Mỗi câu chọn một đáp án đúng nhất.
- **Tài liệu:** Theo quy định của giảng viên khi tổ chức mock exam.

### Câu 1 (L.O.3.3)

Trong segmentation với foreground rất hiếm, lựa chọn nào thường hữu ích để giảm ảnh hưởng mất cân bằng?

- **A.** Focal/Tversky hoặc class weighting.
- **B.** Chỉ dùng accuracy.
- **C.** Bỏ toàn bộ pixel background khỏi dữ liệu.
- **D.** Dùng softmax trên batch dimension.

### Câu 2 (L.O.2.1)

Một hộp dạng `cxcywh=(50,40,20,10)`. Dạng xyxy tương ứng là gì?

- **A.** (30,30,70,50)
- **B.** (40,35,60,45)
- **C.** (50,40,70,50)
- **D.** (40,30,60,50)

### Câu 3 (L.O.3.1)

Nếu NMS threshold IoU giảm mạnh, hiệu ứng nào dễ xảy ra?

- **A.** Giữ nhiều box trùng hơn.
- **B.** Suppress mạnh hơn các box chồng lấp, có thể làm mất detection gần nhau.
- **C.** Không ảnh hưởng kết quả.
- **D.** Chuyển box sang mask.

### Câu 4 (L.O.1.2)

DETR dùng Hungarian matching trong training chủ yếu để làm gì?

- **A.** Gán one-to-one giữa prediction queries và ground-truth objects.
- **B.** Chọn learning rate.
- **C.** Tạo anchor ở mọi pixel.
- **D.** Thực hiện NMS sau inference.

### Câu 5 (L.O.1.2)

Khi báo cáo `mAP@[.5:.95]`, ý nghĩa tổng quát là gì?

- **A.** Accuracy trung bình qua batch.
- **B.** AP được trung bình qua nhiều ngưỡng IoU và lớp.
- **C.** Chỉ AP tại IoU=0.5.
- **D.** Loss trung bình của box regression.

### Câu 6 (L.O.2.2)

Đoạn code báo lỗi `Expected all tensors to be on the same device`. Nguyên nhân trực tiếp thường là gì?

- **A.** Model và input/target nằm khác CPU/GPU.
- **B.** Batch size quá nhỏ.
- **C.** Learning rate quá thấp.
- **D.** Dropout đang tắt.

### Câu 7 (L.O.2.2)

Phát biểu nào phân biệt đúng `model.eval()` và `torch.no_grad()`?

- **A.** Cả hai đều xóa tham số.
- **B.** `eval()` đổi hành vi module như Dropout/BatchNorm; `no_grad()` tắt ghi đồ thị gradient.
- **C.** `eval()` tắt optimizer; `no_grad()` đổi BatchNorm statistics.
- **D.** Hai lệnh hoàn toàn tương đương.

### Câu 8 (L.O.2.2)

`x_det = x.detach()` khác `x_copy = x.clone()` chủ yếu thế nào?

- **A.** detach cắt liên hệ gradient; clone tạo bản sao dữ liệu nhưng vẫn có thể nằm trong graph.
- **B.** clone luôn chuyển tensor sang CPU.
- **C.** detach đổi dtype.
- **D.** Hai thao tác luôn giống nhau.

### Câu 9 (L.O.2.2)

Nếu quên `optimizer.zero_grad()` trước mỗi bước cập nhật thông thường, điều gì xảy ra?

- **A.** Gradient mặc định được cộng dồn qua các backward.
- **B.** Loss tự trở thành 0.
- **C.** Model tự chuyển sang eval.
- **D.** Optimizer xóa toàn bộ weights.

### Câu 10 (L.O.3.2)

Bạn tích lũy gradient 4 mini-batch rồi mới `optimizer.step()`. Nếu scheduler được định nghĩa theo optimizer update, nên gọi `scheduler.step()` khi nào?

- **A.** Sau mỗi mini-batch.
- **B.** Sau mỗi `optimizer.step()`, tức mỗi 4 mini-batch.
- **C.** Chỉ cuối training.
- **D.** Trước `loss.backward()` đầu tiên.

### Câu 11 (L.O.2.2)

Trong mixed-precision training, `GradScaler` chủ yếu giúp gì?

- **A.** Tăng kích thước ảnh.
- **B.** Giảm nguy cơ gradient FP16 bị underflow bằng loss scaling động.
- **C.** Thay thế optimizer.
- **D.** Biến mọi tensor thành int8.

### Câu 12 (L.O.1.2)

VAE loss thường gồm hai thành phần chính nào?

- **A.** Reconstruction term và KL divergence.
- **B.** Classification CE và NMS.
- **C.** GAN discriminator loss và IoU.
- **D.** Token loss và beam penalty.

### Câu 13 (L.O.3.1)

Reparameterization trick trong VAE viết z = μ + σ⊙ε với ε~N(0,I) để làm gì?

- **A.** Cho phép gradient truyền qua μ và σ dù có sampling.
- **B.** Loại bỏ decoder.
- **C.** Tạo discrete latent bắt buộc.
- **D.** Đảm bảo reconstruction hoàn hảo.

### Câu 14 (L.O.1.2)

GAN sinh ảnh rất giống một vài mẫu nhưng gần như bỏ qua nhiều mode dữ liệu. Hiện tượng này gọi là gì?

- **A.** Teacher forcing
- **B.** Mode collapse
- **C.** Exposure bias
- **D.** Data leakage

### Câu 15 (L.O.2.1)

Trong DDPM cơ bản, mạng denoiser thường được train để dự đoán gì từ x_t và timestep t?

- **A.** Ground-truth class
- **B.** Noise ε đã được thêm
- **C.** Learning rate
- **D.** Embedding tokenizer

### Câu 16 (L.O.1.1)

Điểm khác biệt tổng quát giữa mô hình discriminative và generative là gì?

- **A.** Discriminative thường mô hình p(y|x), còn generative học phân phối dữ liệu như p(x) hoặc p(x,y).
- **B.** Generative không dùng neural network.
- **C.** Discriminative luôn tạo được ảnh.
- **D.** Hai loại hoàn toàn giống nhau.

### Câu 17 (L.O.2.1)

Huấn luyện causal language model trên chuỗi token [x1,x2,x3,x4] thường tạo cặp input-target nào?

- **A.** Input [x1,x2,x3], target [x2,x3,x4].
- **B.** Input và target giống hệt không shift.
- **C.** Input [x4], target [x1].
- **D.** Target là class duy nhất cho cả câu.

### Câu 18 (L.O.3.1)

Giảm temperature từ 1.0 xuống 0.3 khi sampling thường có tác dụng nào?

- **A.** Làm phân phối xác suất sắc hơn và output ít ngẫu nhiên hơn.
- **B.** Tăng số lớp Transformer.
- **C.** Tắt causal mask.
- **D.** Bắt buộc dùng beam search.

### Câu 19 (L.O.3.1)

KV-cache khi sinh tự hồi quy giúp giảm tính toán bằng cách nào?

- **A.** Lưu K,V của các token trước để không chiếu lại toàn bộ prefix ở mỗi bước.
- **B.** Lưu gradient training.
- **C.** Bỏ mọi attention head.
- **D.** Tăng vocabulary.

### Câu 20 (L.O.3.1)

Trong LoRA, tăng rank r thường dẫn đến điều gì?

- **A.** Giảm số tham số trainable.
- **B.** Tăng năng lực adapter nhưng cũng tăng tham số trainable.
- **C.** Không thay đổi gì.
- **D.** Xóa base model.

### Câu 21 (L.O.3.2)

Mục tiêu chính của weight quantization 8-bit/4-bit cho LLM là gì?

- **A.** Giảm memory/bandwidth, chấp nhận nguy cơ sai số lượng tử hóa.
- **B.** Tăng vocabulary.
- **C.** Thay attention bằng RNN.
- **D.** Bắt buộc tăng số token context.

### Câu 22 (L.O.2.1)

Trong CLIP với batch B=12, sau khi có image embedding và text embedding đã project cùng chiều, similarity matrix có shape nào?

- **A.** (12,12)
- **B.** (12,D,12)
- **C.** (D,D)
- **D.** (24,D)

### Câu 23 (L.O.1.2)

Trong contrastive loss kiểu CLIP với cặp dữ liệu được căn đúng theo index, positive pairs nằm ở đâu trên similarity matrix?

- **A.** Đường chéo chính.
- **B.** Chỉ hàng đầu tiên.
- **C.** Chỉ cột cuối.
- **D.** Mọi phần tử off-diagonal.

### Câu 24 (L.O.1.1)

Hệ thống RGB + depth nối trực tiếp thành 4 kênh trước convolution đầu tiên là loại fusion nào?

- **A.** Late fusion
- **B.** Early/input-level fusion
- **C.** Q-Former
- **D.** Retrieval reranking

### Câu 25 (L.O.2.1)

Cross-attention dùng text làm query Q có T token, image làm K/V có N token. Output sequence length là bao nhiêu?

- **A.** N
- **B.** T
- **C.** T+N
- **D.** 1

### Câu 26 (L.O.3.3)

Q-Former trong BLIP-2 chủ yếu đóng vai trò gì?

- **A.** Nén/chọn thông tin ảnh bằng learned query tokens trước khi nối sang language model.
- **B.** Thay toàn bộ image encoder bằng CNN ngẫu nhiên.
- **C.** Chỉ làm NMS.
- **D.** Chỉ chuẩn hóa text embedding.

### Câu 27 (L.O.3.1)

Một mô hình shared trunk có hai task loss L1 và L2. Công thức L=0.2L1+2.0L2 nói lên điều gì?

- **A.** Hai loss bắt buộc cùng scale.
- **B.** Task 2 được gán trọng số lớn hơn trong tổng objective theo hệ số hiện tại.
- **C.** Task 1 không được backprop.
- **D.** Đây không phải multitask.

### Câu 28 (L.O.3.1)

Nếu ∇L_a · ∇L_b < 0 trên shared trunk, cách hiểu phù hợp nhất là gì?

- **A.** Hai task có gradient xung đột.
- **B.** Hai task hoàn toàn giống nhau.
- **C.** Loss đã đạt 0.
- **D.** Không thể backprop.

### Câu 29 (L.O.3.3)

Pipeline text prompt → Grounding DINO → boxes → SAM → masks giải quyết bài toán gì?

- **A.** Text-conditioned open-vocabulary segmentation.
- **B.** Chỉ image classification.
- **C.** Language modeling thuần.
- **D.** Audio tagging.

### Câu 30 (L.O.3.3)

Dataset multitask có classification label cho tất cả mẫu nhưng segmentation mask chỉ có cho 40%. Cách training nào hợp lý nhất?

- **A.** Dùng task-specific mask: classification loss tính trên mẫu có class label, segmentation loss chỉ tính trên mẫu có mask.
- **B.** Gán toàn bộ 60% mask thiếu thành background ground truth.
- **C.** Bỏ classification và chỉ giữ segmentation.
- **D.** Chỉ sử dụng 40% dataset cho mọi task.
