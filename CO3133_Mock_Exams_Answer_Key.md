# CO3133 - Mock Exams: Đáp án

Ho Chi Minh University of Technology (HCMUT)

*Tài liệu dành cho giảng viên / chữa bài*

Đề: [CO3133_Mock_Exams_A_B.md](CO3133_Mock_Exams_A_B.md)

## Mock Exam A - Bảng đáp án nhanh

| Câu | Đáp án | Tuần | Topic |
|---:|:---:|:---:|---|
| 1 | **B** | 2 | Loss cho phân loại nhị phân |
| 2 | **C** | 2 | Chia dữ liệu theo thời gian |
| 3 | **A** | 1 | Metric cho dữ liệu mất cân bằng |
| 4 | **B** | 2 | Overfitting và early stopping |
| 5 | **B** | 2 | Data leakage trong preprocessing |
| 6 | **B** | 2 | Đếm tham số MLP |
| 7 | **B** | 8 | Tính metric theo mẫu |
| 8 | **A** | 3 | Dropout |
| 9 | **C** | 3 | Conv2D output shape |
| 10 | **A** | 3 | Tham số convolution |
| 11 | **B** | 3 | Depthwise separable convolution |
| 12 | **B** | 3 | Dilated convolution |
| 13 | **B** | 3 | Transposed convolution |
| 14 | **A** | 3 | Normalization |
| 15 | **B** | 3 | Residual connection |
| 16 | **B** | 3 | Transfer learning |
| 17 | **A** | 4 | RNN tensor shape |
| 18 | **B** | 4 | LSTM gates |
| 19 | **A** | 4 | Exploding gradients |
| 20 | **B** | 4 | Padding và mask |
| 21 | **A** | 5 | Attention tensor shapes |
| 22 | **A** | 5 | Causal mask |
| 23 | **A** | 5 | Positional information |
| 24 | **C** | 5 | Multi-head attention |
| 25 | **B** | 5 | Transformer families |
| 26 | **C** | 5 | Vision Transformer patching |
| 27 | **B** | 5 | LoRA |
| 28 | **A** | 6 | UNet skip connection |
| 29 | **A** | 6 | Segmentation output/loss |
| 30 | **B** | 6 | Segmentation boundary metrics |

## Mock Exam A - Giải thích ngắn

**Câu 1: B** - Tuần 2: Loss cho phân loại nhị phân

`BCEWithLogitsLoss` nhận raw logits và target float cùng shape; không cần sigmoid bên ngoài.

**Câu 2: C** - Tuần 2: Chia dữ liệu theo thời gian

Dữ liệu thời gian phải tôn trọng thứ tự để tránh để thông tin tương lai rò vào train.

**Câu 3: A** - Tuần 1: Metric cho dữ liệu mất cân bằng

Accuracy có thể đánh lừa khi lớp dương rất hiếm; precision, recall và F1 phản ánh trực tiếp lớp cần quan tâm.

**Câu 4: B** - Tuần 2: Overfitting và early stopping

Khoảng cách train-validation tăng là dấu hiệu overfitting; dùng validation để chọn checkpoint, không dùng test để tuning.

**Câu 5: B** - Tuần 2: Data leakage trong preprocessing

Thống kê preprocessing phải được fit chỉ trên train rồi áp sang validation/test.

**Câu 6: B** - Tuần 2: Đếm tham số MLP

20×50 + 50×4 = 1,200.

**Câu 7: B** - Tuần 8: Tính metric theo mẫu

Mean batch loss phải được trọng số theo số mẫu nếu batch có kích thước khác nhau.

**Câu 8: A** - Tuần 3: Dropout

Dropout là regularization ngẫu nhiên ở train; eval dùng đầy đủ activation theo cơ chế rescaling tương ứng.

**Câu 9: C** - Tuần 3: Conv2D output shape

floor((64+2×1-3)/2)+1 = 32.

**Câu 10: A** - Tuần 3: Tham số convolution

32×16×3×3 = 4,608.

**Câu 11: B** - Tuần 3: Depthwise separable convolution

Depthwise xử lý không gian theo từng kênh; pointwise trộn kênh, thường giảm tham số và FLOPs so với convolution chuẩn.

**Câu 12: B** - Tuần 3: Dilated convolution

Dilation tăng khoảng cách giữa các vị trí kernel, mở rộng vùng nhìn nhưng giữ số weight.

**Câu 13: B** - Tuần 3: Transposed convolution

`ConvTranspose2d` thường dùng để tăng kích thước không gian trong decoder.

**Câu 14: A** - Tuần 3: Normalization

BatchNorm dùng batch/running statistics; LayerNorm chuẩn hóa theo chiều đặc trưng trong từng mẫu/token.

**Câu 15: B** - Tuần 3: Residual connection

Residual/identity path tạo đường truyền gần trực tiếp cho tín hiệu và gradient, giúp tối ưu mạng sâu.

**Câu 16: B** - Tuần 3: Transfer learning

Với dữ liệu nhỏ, freeze rồi gradual unfreezing thường giúp giữ representation pretrained và giảm overfitting.

**Câu 17: A** - Tuần 4: RNN tensor shape

`batch_first=True` tạo output (B,T,H).

**Câu 18: B** - Tuần 4: LSTM gates

Forget gate điều khiển mức giữ/bỏ của cell state trước đó.

**Câu 19: A** - Tuần 4: Exploding gradients

Gradient clipping giới hạn norm hoặc giá trị gradient để giảm exploding gradients.

**Câu 20: B** - Tuần 4: Padding và mask

Mask hoặc sequence lengths giúp attention/loss không coi padding là dữ liệu thật.

**Câu 21: A** - Tuần 5: Attention tensor shapes

Phần hai chiều cuối là (Tq,Dh) @ (Dh,Tk) = (Tq,Tk).

**Câu 22: A** - Tuần 5: Causal mask

Causal mask chặn attention đến vị trí tương lai để giữ đúng bài toán next-token prediction.

**Câu 23: A** - Tuần 5: Positional information

Self-attention thuần không mang thông tin thứ tự vị trí; cần positional encoding/scheme.

**Câu 24: C** - Tuần 5: Multi-head attention

384 / 6 = 64.

**Câu 25: B** - Tuần 5: Transformer families

Encoder bidirectional phù hợp các bài understanding/token classification cần ngữ cảnh hai phía.

**Câu 26: C** - Tuần 5: Vision Transformer patching

224/16 = 14 patch mỗi chiều, nên 14×14 = 196.

**Câu 27: B** - Tuần 5: LoRA

LoRA giữ base weight và học một cập nhật low-rank ΔW = BA.

**Câu 28: A** - Tuần 6: UNet skip connection

Skip connection truyền feature độ phân giải cao sang decoder để phục hồi biên và chi tiết.

**Câu 29: A** - Tuần 6: Segmentation output/loss

CrossEntropy cho segmentation dùng K logits mỗi pixel và target là class index từng pixel.

**Câu 30: B** - Tuần 6: Segmentation boundary metrics

Hausdorff đo khoảng cách biên cực đại nên nhạy với điểm biên lệch xa; HD95 bền hơn với outlier.

## Mock Exam B - Bảng đáp án nhanh

| Câu | Đáp án | Tuần | Topic |
|---:|:---:|:---:|---|
| 1 | **A** | 6 | Imbalanced segmentation |
| 2 | **B** | 7 | Bounding box formats |
| 3 | **B** | 7 | NMS |
| 4 | **A** | 7 | DETR matching |
| 5 | **B** | 7 | Detection evaluation |
| 6 | **A** | 8 | Device mismatch |
| 7 | **B** | 8 | Eval mode và autograd |
| 8 | **A** | 8 | detach và clone |
| 9 | **A** | 8 | Gradient accumulation |
| 10 | **B** | 8 | Scheduler và gradient accumulation |
| 11 | **B** | 8 | Mixed precision |
| 12 | **A** | 9 | VAE objective |
| 13 | **A** | 9 | VAE reparameterization |
| 14 | **B** | 9 | GAN failure mode |
| 15 | **B** | 9 | Diffusion training target |
| 16 | **A** | 9 | Generative vs discriminative |
| 17 | **A** | 10 | Shifted next-token labels |
| 18 | **A** | 10 | Temperature decoding |
| 19 | **A** | 10 | KV cache |
| 20 | **B** | 10 | LoRA rank |
| 21 | **A** | 10 | Quantization |
| 22 | **A** | 11 | CLIP similarity matrix |
| 23 | **A** | 11 | InfoNCE positives |
| 24 | **B** | 11 | Early fusion |
| 25 | **B** | 11 | Cross-attention shapes |
| 26 | **A** | 11 | Q-Former |
| 27 | **B** | 11 | Multitask loss weighting |
| 28 | **A** | 11 | Negative transfer |
| 29 | **A** | 11 | Grounded-SAM |
| 30 | **A** | 11 | Missing labels trong multitask |

## Mock Exam B - Giải thích ngắn

**Câu 1: A** - Tuần 6: Imbalanced segmentation

Focal/Tversky/weighting điều chỉnh đóng góp của lớp khó hoặc hiếm tốt hơn accuracy hay CE thuần trong nhiều trường hợp.

**Câu 2: B** - Tuần 7: Bounding box formats

x1=50-10=40; y1=40-5=35; x2=60; y2=45.

**Câu 3: B** - Tuần 7: NMS

Ngưỡng thấp khiến nhiều cặp box bị xem là trùng và bị suppress sớm hơn.

**Câu 4: A** - Tuần 7: DETR matching

Hungarian matching tạo phép gán tối ưu một-một giữa prediction set và ground truth.

**Câu 5: B** - Tuần 7: Detection evaluation

`mAP@[.5:.95]` tổng hợp AP qua nhiều IoU threshold và thường average theo lớp.

**Câu 6: A** - Tuần 8: Device mismatch

Model và các tensor tham gia phép toán phải ở cùng device.

**Câu 7: B** - Tuần 8: Eval mode và autograd

`eval()` tác động tới mode của module; `no_grad()` tác động tới autograd. Inference thường cần cả hai.

**Câu 8: A** - Tuần 8: detach và clone

detach tách khỏi graph; clone sao chép tensor nhưng operation clone vẫn có thể được autograd theo dõi.

**Câu 9: A** - Tuần 8: Gradient accumulation

PyTorch tích lũy .grad cho đến khi được reset.

**Câu 10: B** - Tuần 8: Scheduler và gradient accumulation

Scheduler theo optimizer update phải tiến cùng nhịp với `optimizer.step()`, không phải micro-batch.

**Câu 11: B** - Tuần 8: Mixed precision

Loss scaling giúp gradient nhỏ không bị underflow khi tính ở precision thấp.

**Câu 12: A** - Tuần 9: VAE objective

VAE kết hợp fit dữ liệu qua reconstruction/likelihood và regularization latent bằng KL divergence.

**Câu 13: A** - Tuần 9: VAE reparameterization

Tách phần ngẫu nhiên ε khỏi tham số giúp backprop qua μ và σ.

**Câu 14: B** - Tuần 9: GAN failure mode

Mode collapse xảy ra khi generator chỉ bao phủ một số mode và thiếu đa dạng.

**Câu 15: B** - Tuần 9: Diffusion training target

DDPM cơ bản thường dùng MSE giữa noise thật ε và noise dự đoán.

**Câu 16: A** - Tuần 9: Generative vs discriminative

Discriminative tập trung p(y|x)/decision boundary; generative mô hình phân phối dữ liệu hoặc joint/conditional sinh dữ liệu.

**Câu 17: A** - Tuần 10: Shifted next-token labels

Causal LM dự đoán token kế tiếp nên target được shift một vị trí.

**Câu 18: A** - Tuần 10: Temperature decoding

Temperature thấp làm softmax distribution sắc hơn và giảm randomness.

**Câu 19: A** - Tuần 10: KV cache

K/V của prefix được tái sử dụng; chỉ token mới cần tạo K/V mới ở mỗi layer.

**Câu 20: B** - Tuần 10: LoRA rank

Rank lớn hơn cho adapter nhiều bậc tự do hơn nhưng tăng số tham số và chi phí.

**Câu 21: A** - Tuần 10: Quantization

Quantization giảm precision để giảm footprint và bandwidth; chất lượng có thể suy giảm.

**Câu 22: A** - Tuần 11: CLIP similarity matrix

Mỗi image embedding so với mọi text embedding trong batch nên tạo ma trận B×B.

**Câu 23: A** - Tuần 11: InfoNCE positives

Nếu image i ghép với text i, positive score là S_ii trên đường chéo.

**Câu 24: B** - Tuần 11: Early fusion

Các modality được ghép ngay ở đầu vào nên là early/input-level fusion.

**Câu 25: B** - Tuần 11: Cross-attention shapes

Attention output có cùng số vị trí với query, nên length bằng T.

**Câu 26: A** - Tuần 11: Q-Former

Q-Former dùng learned queries cross-attend image features để tạo bridge gọn sang LLM.

**Câu 27: B** - Tuần 11: Multitask loss weighting

Các hệ số λ điều khiển đóng góp tương đối của từng task vào objective tổng.

**Câu 28: A** - Tuần 11: Negative transfer

Dot product âm cho thấy gradient hai task có xu hướng kéo shared parameters theo hướng đối nghịch.

**Câu 29: A** - Tuần 11: Grounded-SAM

Grounding DINO định vị đối tượng theo prompt; SAM biến box thành mask.

**Câu 30: A** - Tuần 11: Missing labels trong multitask

Masked task losses cho phép mỗi mẫu chỉ đóng góp vào các task mà nó có nhãn thật.
