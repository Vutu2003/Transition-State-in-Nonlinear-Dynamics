---
schema_version: "1.0"

paper_id: Carpenter_2011_EarlyWarningsUnknownNonlinearShifts
title: "Early warnings of unknown nonlinear shifts: a nonparametric approach"
authors:
  - S. R. Carpenter
  - W. A. Brock
year: 2011
journal: Ecology
volume: "92"
issue: "12"
pages: "2196–2201"
doi: "10.1890/11-0716.1"
url: "https://esajournals.onlinelibrary.wiley.com/doi/full/10.1890/11-0716.1"
pdf_path: "paper_methodology/3 Early warnings of unknown nonlinear shifts  a nonparametric approach.pdf"

publisher_article_type: Report
article_type: original_research
article_subtypes: [computational]
classification_reason: "Bài áp dụng các estimator moment phi tham số của drift–diffusion–jump vào cảnh báo sớm và trực tiếp đánh giá chúng bằng Monte Carlo trên mô hình phú dưỡng, với đối chứng tắt jump."
classification_confidence: high

research_group: methodological
research_topics: [critical-transitions, tipping-theory, nonlinear-dynamics, nonlinear-time-series-analysis, dynamical-characterization, early-warning-signals, detection]
application_domains: [lake-ecology, eutrophication]
phenomena: [regime-shift, critical-slowing-down, state-dependent-diffusion, flickering, intermittent-jumps]
tipping_mechanisms: [B-tipping]
theoretical_concepts: [fold-bifurcation, drift-diffusion-jump, infinitesimal-conditional-moments, infill-sampling, long-span-sampling]
dynamical_models: [scalar-lake-eutrophication, univariate-drift-diffusion-jump]
research_methods: [gaussian-kernel-regression, numerical-simulation, monte-carlo, ablation-of-exogenous-jumps]

evidence_types: [analytical-result, numerical-simulation, computational-validation]
evidence_origin: [original, secondary]

reading_status: unknown
reading_depth: unknown
note_status: source-checked
source_review_scope: "Đã đọc bản xuất bản 6 trang, kiểm tra Eqs. (1–12), Figs. 1–2, references, Appendix A (Fig. A1) và Supplement 1 (Bandi4d.r). Đối chiếu metadata Wiley và danh mục tệp Figshare."
human_verified: false

date_first_read: null
date_reviewed: "2026-12-22"
last_updated: "2026-12-22"
discovery_source: null
inclusion_reason: "Đánh giá độ chính xác của EWS suy ra từ các moment cục bộ khi dữ liệu có khuếch tán phụ thuộc trạng thái và các increment lớn, với đối chứng tắt cú sốc rời rạc."

code_url: "https://doi.org/10.6084/m9.figshare.3552168.v1"
data_url: null
supplementary_materials:
  - "https://doi.org/10.6084/m9.figshare.3552171.v1"
  - "https://doi.org/10.6084/m9.figshare.3552168.v1"
correction_or_erratum: null

tags: [early-warning-signals, nonparametric-estimation, jump-diffusion, total-variance, jump-intensity, flickering, high-frequency-sampling]
---
# Carpenter & Brock (2011) — Early warnings of unknown nonlinear shifts: a nonparametric approach

## 01. Research Overview

**Paper-reported.** Bài dùng một drift–diffusion–jump model như surrogate cho động lực chưa biết, rồi ước lượng các thành phần từ moment bậc 1, 2, 4 và 6 của increment, có điều kiện theo mức hiện tại của chuỗi. Trong 1.000 quỹ đạo phú dưỡng có diffusion và jump, total standard deviation $\sigma_T$ cho độ phân tán tương đối thấp nhất trong các chỉ báo được so sánh, dù bị ước lượng thấp gần chuyển trạng thái. Drift và slope suy từ drift có độ bất định cao. Jump intensity ước lượng $\widehat\lambda$ tăng ngay cả khi tắt jump trong mô phỏng. Điều này cho thấy estimator nhạy với increment lớn, còn nguồn gốc của các increment cần bằng chứng riêng. (Abstract, Results tr. 2198–2199, Fig. A1, Discussion tr. 2200.)

**Phân loại.** Wiley xếp bài vào mục *Report*. Đây là `original_research` với độ chắc chắn cao vì các kết quả chính đến từ áp dụng estimator cho một thiết kế Monte Carlo mới, có structural ground truth và đối chứng tắt jump. Nghiên cứu tập trung vào phương pháp time-series và hệ sinh thái hồ. [Trang xuất bản Wiley](https://esajournals.onlinelibrary.wiley.com/doi/full/10.1890/11-0716.1).

**Nguồn.** Bản xuất bản 2011-12-01, *Ecology* 92(12), 2196–2201. Trang in 2196–2201 ứng với PDF p. 1–6. Nội dung và hình được kiểm tra trong PDF được giao. Appendix A và Supplement 1 được đối chiếu trực tiếp với các tệp từ bộ sưu tập Wiley trên Figshare. Hai nguồn này chứa Fig. A1 và hàm R, còn raw trajectories và script mô phỏng là `Not reported`. Tra cứu theo DOI chưa xác minh được correction hoặc erratum. [PDF được giao](<../../paper_methodology/3 Early warnings of unknown nonlinear shifts  a nonparametric approach.pdf>) · [Appendix A](https://doi.org/10.6084/m9.figshare.3552171.v1) · [Supplement 1](https://doi.org/10.6084/m9.figshare.3552168.v1) · [Bộ sưu tập Figshare](https://doi.org/10.6084/m9.figshare.c.3304260).

## 02. Background and Motivation

Lý thuyết EWS quanh bifurcation thường xuất phát từ mô hình đơn giản với cơ chế đã biết. Khi áp dụng cho chuỗi quan sát, hình dạng drift/diffusion và driver tới hạn có thể đều ẩn. Introduction nhận diện hai nguồn biến động khác nhau, *squealing* do khuếch đại các cú sốc nhỏ thường xuyên và *flickering* do đôi lúc có excursion lớn khi resilience thấp. Nhiễu môi trường lớn hoặc forcing nhanh có thể làm cửa sổ cảnh báo ngắn. Các nghiên cứu paleoclimate, plankton, whole-lake và các nghiên cứu lý thuyết được dẫn là **secondary evidence** trong hồ sơ này. (Introduction tr. 2196, Literature Cited tr. 2201.)

Các tác giả đặt câu hỏi trong bối cảnh sensor tự động cho phép lấy mẫu dày. Infill có thể cải thiện ước lượng local variability trong điều kiện phù hợp. Tách diffusion và jump từ increment được kỳ vọng cho biết liệu phần variance tăng đến từ nhiều dao động nhỏ hay một số increment rất lớn. Mô hình surrogate sử dụng thông tin cấu trúc về dạng quá trình ngẫu nhiên, trong khi để dạng hàm của các thành phần phụ thuộc state được ước lượng từ dữ liệu. (Introduction tr. 2196, Approach tr. 2197.)

## 03. Research Problem and Contributions

**AI-derived interpretation** từ Approach, Methods và Results, tr. 2196–2199.

1. Từ một chuỗi scalar lấy mẫu đều, có thể ước lượng các chỉ báo của drift, diffusion và jump như thế nào khi $f$, $g$, driver và ngưỡng chưa biết?
2. Gần chuyển trạng thái, ước lượng nào bám sát giá trị thật và có độ phân tán thấp qua nhiều quỹ đạo?
3. Khi đặt quá trình jump thật bằng zero, thuật toán còn báo jump intensity tăng hay không?

**Paper-reported.** Đóng góp là đưa các estimator jump–diffusion của Bandi & Nguyen (2003) và Johannes (2004) vào phân tích EWS cho mô hình hồ, so với cấu trúc sinh dữ liệu đã biết, rồi dùng đối chứng tắt jump để diễn giải giới hạn nhận diện. Bài cung cấp mã R cho estimator univariate. Kết quả tiệm cận về estimator và lấy mẫu được dẫn từ tài liệu trước, còn các kết quả số là của bài. (Approach tr. 2197, Methods và Results tr. 2198–2199, Supplement 1.)

## 04. Theoretical Foundations

### Drift, diffusion và jump

Drift là tốc độ đổi trung bình cục bộ. Diffusion biểu diễn biến động Brownian có quy mô increment điển hình tỷ lệ với $\sqrt{\Delta}$. Compound jumps biểu diễn các biến động rời rạc, với xác suất khoảng $\lambda\,dt$ trong khoảng nhỏ. Bài giả định driver $\theta_t$ tiến chậm tới $\theta_C$, dùng mô hình tổng quát và surrogate sau. (Approach tr. 2196–2197, Eqs. (1–2).)

$$
\begin{aligned}
dX_t &= f(X_t,\theta_t)\,dt+g(X_t,\theta_t)\,dW_t+dJ_t,\\
dX_t &\approx \mu(X_{t-},\theta_t)\,dt+\sigma_D(X_{t-},\theta_t)\,dW_t
       +d\left(\sum_{n=1}^{N_t} Z_n\right).
\end{aligned}
$$

$X_{t-}$ là state ngay trước increment, $N_t$ đếm jump, $Z$ có mean zero và variance $\sigma_Z^2$ dưới Gaussian jump-size model. Trong mô phỏng, biên độ được ký hiệu $\sigma_J$. Nếu độ trễ nhỏ, một jump trở lên hiếm, các hệ số thay đổi ít trong một bước và các cú sốc có những moment thích hợp, các conditional moments chuẩn hóa theo thời gian có quan hệ sau. Đây là **AI-derived interpretation** của Eqs. (3–9), sử dụng Gaussian fourth/sixth moments.

$$
\begin{aligned}
M_1 &\approx \mu,&
M_2 &\approx \sigma_T^2=\sigma_D^2+\lambda\sigma_Z^2,\\
M_4 &\approx 3\lambda\sigma_Z^4,&
M_6 &\approx 15\lambda\sigma_Z^6.
\end{aligned}
$$

Do đó $M_6/(5M_4)$ gợi ý jump variance khi jump thực sự đóng góp chủ đạo vào các moment bậc cao. $M_2$ là raw second moment của increment chia cho $\Delta$, có đích là variance rate trong giới hạn lấy mẫu dày. $\sigma_T=\sqrt{M_2}$ là đại lượng vẽ trong kết quả. Sample variance của level trong một cửa sổ và stationary variance quanh cân bằng là những đại lượng khác với variance rate này. (Approach tr. 2197, Eqs. (3), (6–9), Fig. 1, Discussion tr. 2200.)

### Drift, phục hồi và sampling

Trong linearization scalar quanh equilibrium $\bar x$ và khi driver giữ cố định, $a=\partial_x f(\bar x,\theta)$ xác định hồi phục cục bộ. Với $a<0$, lag-one coefficient ở khoảng lấy mẫu $\Delta$ xấp xỉ $e^{a\Delta}$. Khi tiến tới fold, $a$ có thể tiến về $0^-$ và lag-one coefficient tăng. Ở $a$ cho trước, $\Delta$ nhỏ cũng đưa $e^{a\Delta}$ về 1 và đưa chỉ báo hồi phục rời rạc dạng $1-e^{a\Delta}$ về 0. Tốc độ hồi phục continuous time $-a$ sống trên thang thời gian khác. Đây là **AI-derived interpretation** của lập luận sampling trong Discussion tr. 2200. Đạo hàm lấy từ drift ước lượng khuếch đại sai số, nhất là khi ước lượng gần biên miền quan sát.

## 05. Research Methodology

### 5.1. Overall Research Workflow

1. Mô phỏng phosphorus trong hồ khi phosphorus đất lưu vực tăng từ từ. Base case có Brownian diffusion phụ thuộc state và các load jumps. Đối chứng giữ thiết lập và đặt $J_i=0$.
2. Căn chỉnh quỹ đạo Monte Carlo theo lần đầu $x$ vượt $2\,\mathrm{g\,m^{-2}}$, giữ 5.000 time steps kết thúc gần ngưỡng.
3. Tính Gaussian kernel-weighted moments của $\delta x$ theo $x$ trên lưới, ước lượng drift và tổng variance rate, rồi suy jump magnitude, jump intensity và diffusion theo Eqs. (5–9).
4. Tổng hợp mean, SD và tỷ lệ SD:mean qua các realization theo $x$. So các đường với diffusion, total SD và jump intensity thật, rồi dùng case không jump để kiểm tra diễn giải các increment lớn. (Methods tr. 2197–2198, Results tr. 2198–2199, Figs. 1–2, A1.)

### 5.2. Base Model or Dataset

Mô hình phú dưỡng lake-water phosphorus một chiều kế thừa Carpenter & Brock (2006). $x$ là phosphorus trên diện tích hồ, $U_i$ là phosphorus đất trong lưu vực và $S$ là phosphorus trầm tích, đều có thang $\mathrm{g\,m^{-2}}$ theo Methods. $c_1U_i$ là input, $c_2x$ là loss, còn $c_3SF(x)$ là recycling. Phản hồi recycling tăng phi tuyến theo $x$ và tạo chuyển chế độ từ phosphorus thấp sang phosphorus cao. Bài tạo toàn bộ trajectories dùng cho kết quả từ mô hình này. (Methods tr. 2197–2198, Eq. (10).)

$$
\begin{aligned}
F(x)&=\frac{x^q}{c_4^q+x^q},\\
b(x,U)&=c_1U-c_2x+c_3SF(x),\\
x_{(i+1)\Delta}&=x_{i\Delta}+b(x_{i\Delta},U_i)\Delta
 +\sigma_RS F(x_{i\Delta})\sqrt{\Delta}\,\varepsilon_{i,R}+J_i .
\end{aligned}
$$

Theo Eq. (11) và cách định nghĩa jump trong Eq. (2), ground truth dùng để đối chiếu là $\mu=b(x,U)$, $\sigma_D=\sigma_RSF(x)$ và $\sigma_T=\sqrt{\sigma_D^2+\lambda\sigma_J^2}$. Eq. (11) dùng $\sigma(x)$ cho thành phần diffusion trong căn. $U$ tại cùng mức $x$ có thể khác qua các trajectory, nên tác giả bỏ đường true drift khỏi Figs. 1 và A1. (Methods tr. 2198, Eqs. (2), (10–11), captions Figs. 1 và A1.)

**AI-derived interpretation.** Với driver cố định, equilibrium thỏa $b=0$, còn điều kiện fold candidate là $b=0$ và $\partial_x b=-c_2+c_3SF'(x)=0$ với điều kiện phi suy biến. Nhánh hút có $b_x<0$ trong continuous-time skeleton. Cơ chế được gán nhãn B-tipping ở cấp deterministic model với forcing chậm. Bài chưa dùng slope ước lượng để xác lập độc lập equilibrium, fold hoặc basin boundary. (Eq. (10), Methods và Results tr. 2198, mô hình nền Carpenter & Brock 2006.)

### 5.3. Model Assumptions

- **Paper-reported.** Lấy mẫu đều với $\Delta$ nhỏ, quan sát trực tiếp scalar $x$, $\theta_t$ thay đổi chậm, Brownian forcing và các jump lớn, ngắt quãng, không tương quan theo thời gian, với Gaussian jump sizes mean zero trong surrogate. Tác giả trung bình hóa ratio moment để làm trơn và lập luận rằng ratio ổn định nếu jump magnitude hằng. (Approach tr. 2197, Eqs. (1–8).)
- **Paper-reported.** Mô phỏng dùng ba chuỗi IID độc lập cho recycling shocks chuẩn, uniform draw và jump sizes chuẩn. Base case đặt $\lambda$ và $\sigma_J$ hằng, còn diffusion phụ thuộc $x$ qua $F$. (Methods tr. 2198, Eqs. (10–11).)
- **AI-generated interpretation.** Kernel nhóm các điểm theo $x$. Khi $U$ thay đổi, hai điểm có cùng $x$ có thể có drift khác nhau. Diễn giải hàm fit như drift cấu trúc ở một $\theta$ cụ thể cần thêm local stationarity hoặc conditioning theo driver. Measurement error, missing data, sampling không đều và observation projection chưa được thử trong thiết kế này. (Eqs. (2–4), (10–11), Discussion tr. 2199–2200.)

### 5.4. Model Construction and Modification

| Component                | Original structure                                                  | Modification                                                                                    | Scientific purpose                                                                           | Source                                      |
| ------------------------ | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------- |
| Lake phosphorus dynamics | Input, loss và recycling phi tuyến từ Carpenter & Brock (2006)   | Triển khai dạng rời rạc một chiều với forcing $U_i$ tăng tuyến tính                 | Benchmark có chuyển trạng thái và có thể đối chiếu thành phần biến thiên thật | Methods tr. 2197–2198, Eq. (10)            |
| Environmental shocks     | Nguồn biến thiên do recycling thường xuyên và load rời rạc | Brownian recycling shock với hệ số $\sigma_RSF(x)$ và Gaussian jump xuất hiện rời rạc | Kiểm tra estimator khi hai nguồn đóng góp vào increment                                | Methods tr. 2198, Eqs. (10–11)             |
| No-jump comparison       | Benchmark có diffusion và jump                                    | Đặt $J_i=0$, giữ state-dependent diffusion và driver                                      | Kiểm tra phản ứng của $\widehat\lambda$ khi cấu trúc sinh dữ liệu không có jump  | Methods tr. 2198, Results tr. 2199, Fig. A1 |

### 5.5. Research and Experimental Design

- **Thông số.** $S=200\,\mathrm{g\,m^{-2}}$, $c_1=0.00115$, $c_2=0.85$, $c_3=0.019$, $c_4=2.4$, $q=8$, $\sigma_R=0.005$, $\sigma_J=0.05$, $\lambda=0.1$, $\Delta=0.1$, $N=10{,}000$. $U_i$ tăng tuyến tính từ 600 đến $1100\,\mathrm{g\,m^{-2}}$ trong $N$ bước. Initial condition, seed, thang thời gian vật lý và xử lý trường hợp crossing trước khi đủ 5.000 bước là `Not reported`. (Methods tr. 2198.)
- **Monte Carlo.** Bài báo cáo 1.000 trajectories và lặp lại phép tính với $J_i=0$. Case có jump báo rõ thống kê qua 1.000 trajectories, còn mục đối chứng và caption A1 không nhắc lại một cỡ mẫu riêng. Bài ghi giữ 5.000 time steps với $x_{5000\Delta}=2$ sau căn theo lần đầu vượt ngưỡng. Cách xử lý overshoot rời rạc và cách tổng hợp qua các mesh theo từng trajectory là `To verify`. (Methods tr. 2198, Results tr. 2198–2199, Appendix A.)
- **Smoothing.** Dùng chung Gaussian bandwidth $0.3$ lần SD của “complete time series” theo Methods và mesh 500 điểm. Tác giả báo cáo kết quả tương tự khi dùng 250 hoặc 1.000 điểm. Cách xác định “complete time series” cho phép tính bandwidth và sweep định lượng theo bandwidth, noise level hoặc forcing rate là `Not reported` trong phần chạy Monte Carlo. (Methods tr. 2198.)
- **Điều kiện jump in trong Eq. (10).** PDF p. 3 in $J_i=0$ nếu $\lambda\Delta>\varepsilon_{i,u}$ và $J_i=\sigma_J\varepsilon_{i,J}$ nếu $\lambda\Delta\le\varepsilon_{i,u}$. Với $\varepsilon_{i,u}$ uniform, đọc nguyên văn cho $\Pr(J_i\ne0)=1-\lambda\Delta=0.99$. Eq. (2) và Eq. (11) tương ứng với xác suất jump khoảng $\lambda\Delta=0.01$ mỗi bước. Đây là mâu thuẫn ảnh hưởng trực tiếp đến tần suất cú sốc. Một bản tái dựng theo thiết kế jump hiếm sẽ suy điều kiện ngược với bản in, nhưng nhánh thực tế dùng trong simulator là `To verify`. Supplement 1 có estimator và thiếu simulator để xác nhận. (Eqs. (2), (10–11), Supplement 1.)

### 5.6. Transition Definition and Criteria

| Mốc                                              | Vai trò                                                                                                                                                              | Nguồn                                        |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| $\theta_C$ hoặc $U_C$                        | Mốc lý thuyết của bifurcation khi driver vượt critical value. Giá trị số của $U_C$ trong benchmark là `Not reported`                                   | Approach tr. 2197, Methods tr. 2198, Eq. (10) |
| Lần đầu $x$ vượt $2\,\mathrm{g\,m^{-2}}$ | Operational cutoff để căn chỉnh và giữ 5.000 bước, dùng cùng tiêu chí thay vì cùng thời điểm lịch qua các replicate                                | Methods tr. 2198                              |
| $x\approx1.7\,\mathrm{g\,m^{-2}}$               | Vùng mà các đường mean theo state bắt đầu có thay đổi rõ theo tác giả. Đây là mốc mô tả, chưa có quy tắc alarm hoặc quy đổi sang lead time | Results tr. 2198–2199, Figs. 1, A1           |
| $x\approx1.9\,\mathrm{g\,m^{-2}}$               | Gần cực đại của mean estimated drift, slope xấp xỉ zero. Đây là đặc trưng của đường mean qua 1.000 realization                                       | Results tr. 2198, Fig. 1                      |

### 5.7. Mechanism Investigation

- **B-tipping ở cấp mô hình.** Tăng $U$ chậm trên drift có recycling feedback tạo chuyển trạng thái trong mô hình nền. Giá trị quan sát tại cutoff là tiêu chí phân tích. Đỉnh của $\widehat\mu$ gợi ý slope gần zero, nhưng ở $x\approx1.9$ dải rộng và slope được lấy từ mean qua 1.000 realization. Bài không dùng continuation hoặc đối chiếu eigenvalue từ estimator để xác định bifurcation empirically. (Approach tr. 2197, Eq. (10), Results tr. 2198.)
- **Flickering và ngoại lực dạng jump.** Tắt $J_i$ giúp khẳng định rằng $\widehat\lambda$ tăng có thể xuất hiện khi generator chỉ còn diffusion và drift. Tác giả quy hiện tượng cho flickering, tức các excursion lớn gần ngưỡng. **AI-generated interpretation.** Thí nghiệm loại được explicit jumps là nguyên nhân bắt buộc trong đối chứng, còn phân biệt flickering với biến thiên diffusion mạnh, sai số moment ở bước hữu hạn và pooling khi driver đổi cần kiểm tra excursion hoặc phân vùng basin trực tiếp. (Results tr. 2198–2199, Fig. A1, Eq. (9).)
- **Phạm vi N-/R-tipping.** Discussion nêu ví dụ noise-induced transition từ Horsthemke & Lefever (1984), thuộc **secondary evidence**, và suy luận chỉ báo variance có thể hữu ích khi drift thiếu critical slowing down. Bài không kiểm tra stochastic escape có kiểm soát ở driver cố định, không quét rate và chưa xác định tương tác B–N hay R-tipping. (Discussion tr. 2200.)

### 5.8. Mathematical and Computational Methods

Đặt $\delta x_i=x_{(i+1)\Delta}-x_{i\Delta}$ và $w_i(x)=\exp[-(x_{i\Delta}-x)^2/(2h_j^2)]/(\sqrt{2\pi}\,h_j)$. Khi $H=n\Delta$, Eqs. (3–4) dùng

$$
\widehat M_n^j(x)=\frac{1}{\Delta}
 \frac{\sum_{i=1}^{n-1} w_i(x)(\delta x_i)^j}{\sum_{i=1}^{n-1}w_i(x)},
\qquad j\in\{1,2,4,6\}.
$$

| Method                           | Scientific purpose                                         | Implementation logic                                                                | Assumptions                                                                                                        | Source                           |
| -------------------------------- | ---------------------------------------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | -------------------------------- |
| Moment bậc 1                    | Ước lượng local drift                                  | $\widehat\mu=\widehat M^1$                                                        | Mean jump zero. Độ phủ theo state và tổng thời gian quan sát đủ để ước lượng mean increment         | Eqs. (2–5), Discussion tr. 2200 |
| Moment bậc 2                    | Ước lượng total variance rate và $\sigma_T$         | $\widehat\sigma_T^2=\widehat M^2$, hình dùng căn bậc hai                      | Bước nhỏ để drift bậc hữu hạn ít ảnh hưởng moment bậc hai                                             | Eq. (6), Fig. 1                  |
| Ratio bậc 6/4                   | Ước lượng jump-size variance dùng chung               | Lấy trung bình ratio $\widehat M^6/\widehat M^4$, rồi chia 5                   | Gaussian jump sizes, jump magnitude thường hằng trong mẫu, denominators đủ lớn                              | Eq. (7), Supplement 1            |
| Moment bậc 4                    | Ước lượng cường độ jump                            | $\widehat\lambda=\widehat M^4/(3\widehat\sigma_Z^4)$                              | Moment bậc cao nhạy với đuôi, sai số $\widehat\sigma_Z^2$ tác động phi tuyến tới $\widehat\lambda$  | Eq. (8), Results tr. 2198–2199  |
| Variance residual                | Phân rã tổng thành Brownian diffusion và jump         | $\widehat\sigma_D^2=\widehat M^2-\widehat\lambda\widehat\sigma_Z^2$               | Bài toán phân rã phụ thuộc cả hai estimator jump. Mã R trả diffusion SD bằng 0 nếu residual nonpositive | Eq. (9), Supplement 1            |
| Monte Carlo mean, SD và SD:mean | Đo độ phân tán và đối chiếu với cấu trúc thật | Tổng hợp theo state, Fig. 1 hiển thị mean $\pm$ SD, Fig. 2 hiển thị tỷ số | Có điều kiện theo benchmark, cách chọn và căn chỉnh trajectory                                            | Figs. 1–2, Fig. A1              |

**Sai khác giữa công thức và mã.** Eq. (7) viết trung bình ratio tại các điểm thời gian $x_{i\Delta}$. `Bandi4d.r` tính các ratio tại `avec`, tức lưới predictor do người dùng cung cấp, rồi lấy trung bình đều trên lưới. Hai cách đặt trọng số khác nhau khi $x$ có mật độ không đều. Mã trả $\widehat\sigma_Z$ scalar và cắt residual diffusion không dương về zero trước khi trả SD. Eq. (9) in phép trừ variance. Những lựa chọn này ảnh hưởng rõ nhất khi high-order moments kém ổn định hoặc jump magnitude ước lượng nhỏ. (Eq. (7), Eq. (9), Supplement 1.)

### 5.9. Data Analysis, Detection and Prediction

Tác giả đọc dấu hiệu theo trục $x$, không dùng mô hình dự báo verified theo trục thời gian. Các curve trong báo cáo sử dụng toàn bộ dữ liệu đã giữ đến cutoff của từng trajectory, sau đó tổng hợp qua Monte Carlo. Vì vậy phát hiện rằng estimator thay đổi ở $x\approx1.7$ chỉ định vị một vùng state trong thiết kế hồi cứu. Để đo lead time trong triển khai, mỗi lần fit phải giới hạn dữ liệu ở thời điểm quyết định và so với một biến cố tương lai có định nghĩa độc lập. Rolling-origin evaluation, alarm threshold, negative controls không chuyển trạng thái, false-alarm rate, miss rate và distribution của forecast lead time là `Not reported`. (Methods tr. 2198, Results tr. 2198–2199, Figs. 1–2, A1.)

### 5.10. Validation Strategy

- **Analytical rationale.** Dùng local moments của jump–diffusion theo tài liệu trước. Các kết quả consistency và sampling được viện dẫn theo Bandi & Nguyen, Bandi & Phillips và Foster & Nelson. Bằng chứng gốc của bài nằm ở phép kiểm tra số. (Approach tr. 2197, Discussion tr. 2200.)
- **Numerical comparison.** Dùng đường ground truth của $\sigma_D,\sigma_T,\lambda$ khi thiết lập mô hình biết trước. Đánh giá bias qua khoảng cách mean–truth và độ phân tán qua SD giữa trajectory. True drift phụ thuộc giá trị $U_i$ tại mỗi realization nên không có đường chuẩn chung. (Eq. (11), Fig. 1.)
- **Controlled numerical ablation.** Tắt $J_i$ và xem có còn tín hiệu $\widehat\lambda$ hay không. Đây là đối chứng tốt cho specificity đối với explicit jump. Đối chứng giữ quá trình tiến gần chuyển trạng thái và chưa đo specificity cho regime shift. (Results tr. 2199, Fig. A1.)

### 5.11. Reproducibility

Supplement 1 cung cấp `Bandi4d.r`, ghi R 2.11.1 và các đầu vào predictor, increment, số increment, time step, bandwidth và mesh. Hàm trả mesh, drift, total SD, diffusion SD, jump-size SD và jump intensity. Figure phụ lục và mã R được xác minh trong danh mục Wiley/Figshare. Raw trajectories, script sinh dữ liệu và tính Monte Carlo, initial conditions, seed và protocol cho endpoint alignment là `Not reported`. **Reproduction status.** Đã đối chiếu công thức in, hình và mã R, chưa chạy tái lập benchmark. Khi tái lập, cần xử lý mâu thuẫn điều kiện jump và ghi rõ convention lấy ratio theo Eq. (7) hoặc theo mã. [Appendix A](https://doi.org/10.6084/m9.figshare.3552171.v1) · [Supplement 1 và mã R](https://doi.org/10.6084/m9.figshare.3552168.v1).

## 06. Results and Scientific Evidence

### Main Results

1. **Chỉ báo nào ổn định nhất?** Trong case có diffusion và jump, các đường mean của $\widehat{\sigma}_D$, $\widehat{\sigma}_T$ và $\widehat\lambda$ tăng rõ quanh $x\approx1.7\,\mathrm{g\,m^{-2}}$. $\widehat{\sigma}_T$ bám gần ground truth hơn hai thành phần riêng và giữ tỷ lệ SD:mean thấp hơn, dù bị underestimate ở vùng cuối. $\widehat\lambda$ tăng quá ground truth $\lambda=0.1$, còn $\widehat{\sigma}_D$ thấp hơn diffusion thật khi $x$ cao. (Results tr. 2198–2199, Figs. 1–2.)
2. **Drift có hỗ trợ nhận diện critical slowing down?** Mean drift theo state có slope gần zero quanh $x=1.9\,\mathrm{g\,m^{-2}}$. Dải SD mở rộng mạnh khi $x$ vượt khoảng $1.8$, và Results nhận xét SD của drift bằng hoặc lớn hơn estimate từ khoảng $1.6$. Một đường mean qua nhiều trajectory có thể ổn định hơn dữ liệu từ một trajectory đơn lẻ. (Results tr. 2198, Figs. 1–2.)
3. **Estimator jump có đặc hiệu cho jump thật?** Với jump thật, mean estimate $\sigma_J$ thấp hơn ground truth và tương quan âm với $\widehat\lambda$. Khi tắt jump, jump-size estimate vẫn dương và nhỏ hơn, quan hệ nghịch mạnh hơn và $\widehat\lambda$ vẫn tăng mạnh gần cutoff. Trong case này, $\widehat{\sigma}_D$ giảm gần zero ở vùng phải của Fig. A1 dù true diffusion tăng. Total SD vẫn bám ground truth tốt hơn. Tác giả diễn giải sự gia tăng của $\widehat\lambda$ là dấu hiệu flickering. (Results tr. 2198–2199, Fig. A1.)

### Original Figure and Table Analysis

Bản chính có hai figures và không có table kết quả. Fig. A1 nằm trong Appendix A. Ba hình dùng mức phosphorus trên trục hoành, nên ngưỡng đọc theo state và không quy thẳng sang time steps.

| Figure  | Biến, trục và legend                                                                                                                                                                                                                                                                                                                                                                                                    | Kết quả và phạm vi được hỗ trợ                                                                                                                                                                                                                                                                                             | Vị trí                              |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| Fig. 1  | Case có diffusion và jump. Trục ngang phosphorus trong hồ ($\mathrm{g\,m^{-2}}$), các panel lần lượt là $\mu,\sigma_D,\sigma_T,\lambda$. Nét đen liền là mean, xám là mean $\pm$ một SD, chấm đen là giá trị thật ở ba panel ngoài drift. Hình in $\mathrm{g\,m^{-2}}$ cho các trục $\mu,\sigma_D,\sigma_T$, còn moment của increment trong Eq. (3) có chuẩn hóa theo $\Delta$ | $\widehat{\sigma}_T$ theo sát đường thật đến gần cutoff rồi thấp hơn. Khi $\widehat\lambda$ tăng mạnh, $\widehat{\sigma}_D$ giảm so với truth. Drift có cực đại về gần $1.9$ với dải rộng. Dải qua zero biểu thị spread theo mô phỏng, khác với p-value                                      | Tr. 2199 (PDF p. 4), Results tr. 2198 |
| Fig. 2  | Cùng case, trục tung là ratio SD:mean của parameter estimate qua Monte Carlo, trục hoành là phosphorus ($\mathrm{g\,m^{-2}}$). Các đường ghi trực tiếp $\mu,\sigma_D,\sigma_T,\lambda$                                                                                                                                                                                                                    | Đường $\sigma_T$ duy trì ratio thấp hơn. Drift có đoạn cao và tăng mạnh ở rìa. Ratio nhạy khi mean gần zero, nên đối chiếu thêm absolute SD ở Fig. 1 để đọc precision                                                                                                                                   | Tr. 2199 (PDF p. 4), Results tr. 2198 |
| Fig. A1 | Case đặt $J_i=0$. Trục ngang *P Mass in Lake*, cùng bố cục drift, diffusion SD, total SD và jump intensity. Nét đen liền là mean, xám là mean $\pm$ một SD, chấm đen là truth ở ba panel. Thang $\lambda$ lớn hơn thang tương ứng ở Fig. 1                                                                                                                                                 | Ground-truth jump intensity bằng zero nhưng estimate tăng ở $x\gtrsim1.7$. $\widehat{\sigma}_D$ gần zero ở vùng $x$ cao trong khi diffusion thật tăng. $\widehat{\sigma}_T$ bám truth tốt hơn và lại có bias thấp gần biên. Tín hiệu $\widehat\lambda$ có thể xuất hiện với continuous generator | Appendix A, Fig. A1, Results tr. 2199 |

### Quantitative Results

| Result                                                        | Value                                              | Unit                                  | Conditions                                                                                                                        | Source                              |
| ------------------------------------------------------------- | -------------------------------------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| Cỡ Monte Carlo báo cáo chính                              | 1.000                                              | Trajectories                          | Case có diffusion và jump                                                                                                       | Methods/Results tr. 2198            |
| Căn chỉnh mỗi trajectory                                   | Ngưỡng $2$, giữ 5.000                         | $\mathrm{g\,m^{-2}}$ và time steps | Lần đầu $x$ vượt ngưỡng                                                                                                  | Methods tr. 2198                    |
| Jump-size SD ground truth và ước lượng                   | Thật 0.05, mean 0.0374, SD giữa lần lặp 0.0053 | Cùng thang $x$                     | 1.000 trajectory có jump                                                                                                         | Results tr. 2198                    |
| Tương quan $\widehat\sigma_J$ với $\widehat\lambda$    | $r=-0.126$                                       | Không thứ nguyên                   | Case có diffusion và jump. Bài không nêu rõ cách rút gọn $\widehat\lambda(x)$ về một giá trị trên mỗi trajectory | Results tr. 2198                    |
| Jump-size estimate khi tắt $J_i$                           | Mean 0.0177, SD 0.00359                            | Cùng thang $x$                     | Đối chứng no-jump. Jump size của cú sốc thật là đại lượng không còn có thể nhận diện khi $\lambda=0$          | Results tr. 2199, Fig. A1           |
| Tương quan khi tắt $J_i$                                 | $r=-0.79$                                        | Không thứ nguyên                   | Theo cách tổng hợp tác giả báo cáo cho đối chứng                                                                        | Results tr. 2199                    |
| Vùng bắt đầu tăng rõ                                    | $x\approx1.7$                                    | $\mathrm{g\,m^{-2}}$                | Cả ba variance-related curves ở case có jump. $\widehat\lambda$ cũng tăng ở case $J_i=0$                                | Results tr. 2198–2199, Figs. 1, A1 |
| Vùng SD của drift tăng mạnh và slope của mean gần zero | Trên khoảng 1.8, slope gần zero quanh 1.9       | $\mathrm{g\,m^{-2}}$                | Case có jump, mean và SD qua Monte Carlo                                                                                        | Results tr. 2198, Fig. 1            |

### Claim–Evidence Mapping

| Scientific claim                                                                                                    | Supporting evidence                                                                               | Evidence type                         | Evidence origin                                               | Source location                             |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------------------------- | ------------------------------------------- |
| $\widehat{\sigma}_T$ chính xác tương đối và có spread thấp hơn các chỉ báo còn lại gần transition | Comparisons với Eq. (11), dải mean $\pm$SD và SD:mean qua MC                                 | computational-validation              | original                                                      | Figs. 1–2, Results tr. 2198–2199          |
| Jump magnitude bị underestimate và liên hệ nghịch với cường độ ước lượng                              | Mean 0.0374, SD 0.0053, true 0.05, $r=-0.126$                                                   | numerical-simulation                  | original                                                      | Results tr. 2198                            |
| $\widehat\lambda$ có thể tăng khi generator không có jump                                                    | Đối chứng $J_i=0$, đường true $\lambda=0$, đường estimate tăng ở $x$ lớn        | numerical-simulation                  | original                                                      | Methods tr. 2198, Results tr. 2199, Fig. A1 |
| Flickering có thể là nguồn increment lớn của case no-jump                                                     | Cơ chế tác giả gán cho kết quả đối chứng dựa trên khái niệm excursion gần ngưỡng | hypothesis                            | original interpretation, dựa trên literature về flickering | Results tr. 2198–2199, Fig. A1             |
| Slope của mean drift gần zero quanh $x=1.9$, drift đơn quỹ đạo khó ước lượng gần cutoff              | Mean và SD của $\widehat\mu$ qua 1.000 mẫu                                                   | numerical-simulation                  | original                                                      | Results tr. 2198, Figs. 1–2                |
| Sampling dày và long span giải quyết các bài toán khác nhau                                                 | Lý thuyết estimation cho diffusion và drift trong các mô hình liên tục được dẫn       | analytical-result                     | secondary                                                     | Introduction tr. 2196, Discussion tr. 2200  |
| Có noise-induced transitions mà drift không có tín hiệu slowing down                                          | Ví dụ do tác giả dẫn từ Horsthemke & Lefever (1984)                                         | published example cited in discussion | secondary                                                     | Discussion tr. 2200                         |

### Scope of Mechanism Verification

Mô hình tạo dữ liệu quy định recycling feedback, $\sigma_D(x)$ và presence/absence của $J_i$. Bằng chứng số hỗ trợ việc estimator tổng variance bền hơn phân rã, đồng thời chứng minh qua một đối chứng rằng explicit jump không cần thiết để $\widehat\lambda$ tăng. Bài không có bằng chứng trực tiếp từ trajectory về lần vượt basin và quay lại, nên attribution flickering trong case no-jump là diễn giải của tác giả. N-tipping độc lập, R-tipping, predictive hazard trên dữ liệu thực và khả năng phân loại nguyên nhân của một increment lớn nằm ngoài kiểm định này. (Methods/Results tr. 2198–2199, Fig. A1, Discussion tr. 2200.)

## 07. Discussion and Authors' Limitations

- Tác giả coi $\widehat{\sigma}_T$ là EWS có precision cao nhất trong số chỉ báo họ đánh giá. Diffusion và jump có thể khó phân biệt gần ngưỡng, trong khi tổng của hai nguồn biến động vẫn ước lượng được tốt hơn. Drift, hồi phục và autocorrelation từ drift cần thận trọng trong vùng gần transition. (Discussion tr. 2200.)
- Tác giả khuyến nghị chọn khoảng theo dõi $H$ dài và bước $\Delta$ ngắn trong điều kiện có thể, chọn bandwidth đủ giảm chatter và còn thấy xu hướng chính. Họ lưu ý kéo dài $H$ có thể làm chuỗi đi qua transition trước khi ra quyết định. Infill giúp variance dưới các giả định được dẫn, trong khi autocorrelation lag-1 tiến gần 1 và drift cần dữ liệu trải dài hơn. (Discussion tr. 2200.)
- Dữ liệu thực có thể cần biến đổi hoặc lọc các deterministic drivers đã biết trước khi fit. Surrogate jump–diffusion cần mô tả được chuỗi ở thang thời gian dùng cho phân tích. Tác giả nêu paleo reconstructions như ví dụ tiềm năng. (Discussion tr. 2199–2200.)
- Phần kết luận đề nghị xem xét mọi EWS có căn cứ trong ứng dụng vì cấu trúc hệ thật và kiểu transition thường chưa biết. Bài đưa ra hướng thực hành, chưa báo cáo prospective validation hoặc một protocol xác định alarm. (Discussion tr. 2200–2201.)

## 08. Critical Evaluation

**AI-generated interpretation.**

- **Độ mạnh của đối chứng.** Việc bỏ $J_i$ trong khi giữ diffusion và forcing cho phép bác bỏ cách đọc “$\widehat\lambda$ tăng đồng nghĩa xác suất explicit jump tăng” trong benchmark này. Để xác định flickering, cần định nghĩa excursion, kiểm tra crossing và quay lại trên cửa sổ thời gian, hoặc định vị basin trong mô hình. Điều này cũng giúp phân biệt flickering với đuôi increment do diffusion tăng khi gần transition. (Eq. (10), Figs. 1, A1.)
- **Phân rã moment ở bước hữu hạn.** Với Brownian increment lý tưởng có variance $v=\sigma_D^2\Delta$ ở một vùng state đồng nhất và không jump, exact Gaussian moments cho $M_4=3v^2/\Delta$ và $M_6=15v^3/\Delta$. Thế vào Eqs. (7–9) theo cách cục bộ cho $\widehat\sigma_Z^2\approx v$ và $\widehat\lambda\approx1/\Delta$ dù dữ liệu liên tục. Đây là ví dụ giải tích về suy biến khi tính ratio mà thiếu jump thật. Kết quả số của A1 còn chịu averaging trên lưới, diffusion không hằng, cutoff và finite-sample variation. (Eqs. (3), (7–9), Fig. A1.)
- **Sai số liên kết.** $\widehat\lambda$ tỷ lệ nghịch với bình phương $\widehat\sigma_Z^2$ khi giữ $\widehat M^4$ cố định. Vì diffusion là residual, jump variance bị quy quá mức sẽ kéo diffusion xuống, và clipping trong R có thể tạo vùng estimate đúng bằng zero. Tương quan âm được báo cáo phù hợp với coupling toán học này, nên chưa cho biết một quan hệ nhân quả riêng. (Eqs. (7–9), Results tr. 2198–2199, Supplement 1.)
- **Bias gần biên và độ nhạy sampling.** Kernel tại vùng $x$ cao có thể chủ yếu nhận trọng số từ phía trái, vì mẫu dừng ở cutoff. Điều này có thể hạ estimate với ground truth tăng nhanh và làm SD tăng do ít increment. Infill có thể tăng thông tin về variance rate khi quan sát đủ sạch. Với nhiễu đo độc lập variance $\tau^2$ trên từng level, raw increment second moment có thêm thành phần $2\tau^2/\Delta$. Lấy mẫu dày hơn vì thế có thể khuếch đại bias từ nhiễu đo nếu chưa mô hình hóa observation process. (Eqs. (3–4), Methods tr. 2198, Discussion tr. 2200.)
- **Phạm vi báo trước.** Độ chính xác theo state có ground truth là thế mạnh của benchmark. Performance làm alarm còn phụ thuộc độ phủ state trước cutoff, ngưỡng phát cảnh báo, mẫu đối chứng không chuyển, driver dynamics và update schedule. Kết quả từ hồ một chiều chưa định lượng effect của partial observation hoặc false positives trên dữ liệu sinh lý. (Methods tr. 2198, Figs. 1–2, A1.)
- **Tái lập.** Mâu thuẫn Eq. (10), khác biệt grid/time ở Eq. (7) và mã, cùng quy trình xử lý crossing cần được ghi rõ khi làm một replication đã chạy. Báo cáo “kết quả tương tự” với số điểm mesh khác mới hỗ trợ robustness định tính đối với độ phân giải lưới. (Methods tr. 2198, Supplement 1.)

## 09. Scientific and Methodological Insights

**AI-generated synthesis.**

- Moment bậc hai nhận diện tổng biến động của increment tốt hơn khi khuếch tán và jump khó tách. Nếu mục tiêu là cảnh báo thay đổi variability, có thể ưu tiên kiểm tra $\widehat{\sigma}_T$ và dùng $\widehat\lambda$ để mô tả phần đuôi, với một benchmark riêng để kiểm chứng jump attribution.
- Cần định nghĩa rõ ba lớp đại lượng gồm total variance rate từ increment, stationary hoặc window variance của level, và return rate từ drift. Chúng có thể tăng hoặc giảm ở các đoạn khác nhau vì trả lời các câu hỏi khác nhau về động lực và nhiễu.
- Giá trị của ablation nằm ở việc giữ nguyên cấu trúc và tắt nguồn shock cụ thể. Có thể bổ sung một nhánh pure diffusion có analytic moments và một nhánh no-transition để biết estimator phản ứng ra sao ngay khi cơ chế cần phát hiện vắng mặt.
- Bước lấy mẫu ngắn, khoảng theo dõi dài và bandwidth lớn hơn ảnh hưởng lên ba nguồn sai số khác nhau. Khi benchmark EWS, nên thay từng yếu tố và đo cùng lead time, false alarms và miss rate để tách sampling effect khỏi cơ chế chuyển trạng thái. (§4, §5.8, §6.)

## 10. Relevance to My Research

**AI-generated interpretation cho Nonlinear Time Series Analysis of Biomedical Signals.** Có thể chuyển giao cách đặt benchmark để kiểm tra EWS cho physiological state transitions khi chỉ có quan sát gián tiếp và tín hiệu chứa cả biến động liên tục lẫn thay đổi đột ngột.

| Thành phần                                     | Ứng dụng ứng viên                                                                                                                                       | Điều kiện kiểm tra                                                                                                                                          |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Increment variance rate $\widehat{\sigma}_T^2$ | Theo dõi biến động cục bộ của một feature liên tục từ nhịp tim beat-to-beat hoặc hô hấp trước một chuyển trạng thái đã gán nhãn    | Tách artifacts, ectopic beats và thay đổi sensor. So sánh với rolling level variance và lag-1 autocorrelation dưới cùng sampling regime               |
| Drift/diffusion/jump separation                  | Đặt latent physiological adaptation trong drift, dao động mức thấp trong diffusion và các perturbation hiếm trong jump process                     | Cần observation model, đơn vị thời gian phù hợp, xác định event labels từ nguồn độc lập và dữ liệu đủ để ước lượng high-order moments |
| Ablation và kiểm tra âm tính                 | Mô phỏng bốn điều kiện có/không có transition và có/không có explicit jumps. Thêm measurement-noise regime shifts để kiểm tra false alerts | Ground truth riêng cho latent transition, jump event và artifact, cùng quy tắc alarm được chọn trước                                                  |
| Pseudo-real-time                                 | Fit trên lịch sử trước từng quyết định và kiểm tra khả năng cảnh báo ở thời gian còn hữu ích                                            | Nhiều biến cố, split theo subject/session, đánh giá false alarms theo thời gian, coverage và phân bố lead time                                        |

**Câu hỏi ứng viên.** Trong chuỗi có partial observation và nhiễu đo, tổng variance rate của increment có phát hiện chuyển trạng thái sớm hơn baseline ở cùng false-alarm rate không? Khi $\widehat\lambda$ tăng nhưng phép đo trực tiếp không ghi một cú sốc rời rạc, phần tăng này phù hợp với excursion của latent dynamics hay với observation artifact? Cần kiểm tra hai câu hỏi bằng mô phỏng có ground truth trước khi đánh giá trên dữ liệu sinh lý. (Phương pháp liên hệ từ §5–§6.)

## 11. Literature Connections

| Nguồn                                                                                                                                                       | Vai trò đối với paper                                                                            | Phạm vi đã kiểm tra                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Federico M. Bandi và Thong H. Nguyen (2003), *On the functional estimation of jump–diffusion models*                                                     | Lý thuyết ước lượng conditional moments, jump intensity và jump-size moments                  | Đối chiếu metadata và abstract của nhà xuất bản. [Journal of Econometrics](https://www.sciencedirect.com/science/article/abs/pii/S0304407603001106) |
| Michael Johannes (2004), *The Statistical and Economic Role of Jumps in Continuous-Time Interest Rate Models*                                              | Cơ sở moment ratio và bandwidth cho jump–diffusion                                               | Theo Literature Cited tr. 2201, toàn văn `Not reviewed`                                                                                                |
| Federico M. Bandi và Peter C. B. Phillips (2003), *Fully Nonparametric Estimation of Scalar Diffusion Models*                                             | Nền tảng sự khác nhau giữa infill và long span                                                 | Đối chiếu metadata/abstract. [Econometrica](https://doi.org/10.1111/1468-0262.00395)                                                                     |
| Stephen R. Carpenter và William A. Brock (2006), *Rising variance: a leading indicator of ecological transition*                                          | Nguồn mô hình phú dưỡng và lý thuyết variance gần điểm chuyển                           | Đối chiếu metadata/abstract. [Ecology Letters](https://doi.org/10.1111/j.1461-0248.2005.00877.x)                                                         |
| William A. Brock và Stephen R. Carpenter (2010), *Interacting regime shifts in ecosystems: implication for early warnings*                                | Cơ sở khái niệm flickering, muffling và magnification                                           | Đối chiếu metadata/abstract. [Ecological Monographs](https://doi.org/10.1890/09-1824.1)                                                                  |
| Raphael Contamin và Aaron M. Ellison (2009), *Indicators of regime shifts in ecological systems: What do we need to know and when do we need to know it?* | Nối kết timing của indicator với khả năng can thiệp                                           | Đối chiếu trang đầu bản xuất bản và abstract. [Ecological Applications](https://doi.org/10.1890/08-0109.1)                                         |
| Stephen R. Carpenter et al. (2011), *Early Warnings of Regime Shifts: A Whole-Ecosystem Experiment*                                                        | Bằng chứng secondary cho return rate và variance trong thiết kế whole-lake                      | Đối chiếu metadata và abstract. [Science](https://doi.org/10.1126/science.1203672)                                                                      |
| Carl Boettiger và Alan Hastings (2012), *Quantifying limits to detection of early warning for critical transitions*                                       | Mở rộng hai mục đích khác nhau là đo precision và đo sensitivity/false alarm của detector | Dựa trên hồ sơ đã có, là hướng đọc nối ngoài references của bài. [Hồ sơ](Boettiger_2012_LimitsToEarlyWarningDetection.md)                 |
| Peter Ashwin et al. (2012), *Tipping points in open systems: bifurcation, noise-induced and rate-dependent examples in the climate system*                 | Thiết kế benchmark có ground truth riêng cho B-, N- và R-tipping                                | Dựa trên hồ sơ đã có, là hướng đọc nối ngoài references của bài. [Hồ sơ](Ashwin_2012_TippingPointsInOpenSystems.md)                       |

## 12. Future Investigation

**Do tác giả nêu.** Dùng chuỗi tần suất cao để đo variance rõ hơn khi có thể, chọn bandwidth giữ được xu hướng, cân nhắc preprocessing hoặc filtering deterministic drivers trong ứng dụng và theo dõi nhiều EWS có căn cứ khi mô hình thật chưa biết. (Discussion tr. 2199–2201.)

**AI-generated suggestions.**

1. Tái dựng benchmark Eq. (10) với điều kiện jump tương thích Eq. (2) và lưu rõ giả thiết vì bản in mâu thuẫn. Đối chiếu phiên bản trung bình ratio theo các observation với phiên bản theo mesh trong mã. Kiểm tra sensitivity với bước $\Delta$, bandwidth, cách giữ 5.000 time steps và cách xử lý x vượt 2.
2. Tái lập Fig. A1 và thêm controls diffusion Gaussian hằng, diffusion phụ thuộc state nhưng không fold, cùng case có fold không có jump. Đánh dấu excursion bằng transition path hoặc basin definition để xem tín hiệu tail-based đồng biến với flickering thật đến đâu.
3. Thiết kế benchmark rolling-origin có alarm threshold, tính false alarms, miss rate và lead time. So sánh $\widehat\sigma_T$ với rolling variance, autocorrelation và return-rate baseline trên dữ liệu có cùng $\Delta$.
4. **To revisit:** điều kiện nhận diện jump ở $\Delta$ hữu hạn, sai số trong ratio bậc 6/4, robustness trước jump-size distribution phi Gaussian, và cách đo sampling sensitivity khi observation noise chi phối increment.

## 13. Systematic Data Extraction

| Extraction field                | Extracted information                                                                                                                                                                                      | Source location                                                   |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Article type                    | `original_research`, publisher label *Report*                                                                                                                                                          | Wiley, Abstract, Methods tr. 2197–2198                           |
| Study design                    | Benchmark mô phỏng một chiều, Monte Carlo và đối chứng $J_i=0$                                                                                                                                   | Methods tr. 2197–2198, Figs. 1–2, A1                            |
| Research problem                | Ước lượng EWS khi cấu trúc sinh dữ liệu và critical driver chưa biết                                                                                                                            | Introduction/Approach tr. 2196–2197                              |
| Research objectives             | Đánh giá precision của total variance, drift, diffusion và jump, kiểm tra phản ứng khi loại jump thật                                                                                            | Abstract, Methods tr. 2197–2198                                  |
| Application domain              | Freshwater lake ecology, eutrophication                                                                                                                                                                    | Methods tr. 2197–2198                                            |
| Investigated phenomenon         | Regime shift, flickering, phát sinh increment lớn, biến thiên tăng trước cutoff                                                                                                                     | Results tr. 2198–2199                                            |
| Tipping mechanism               | Drift-driven fold trong deterministic skeleton theo mô hình nền, có diffusion và tùy scenario có jump. Noise-induced transitions được thảo luận từ literature                                 | Eqs. (1), (10), Discussion tr. 2200, §5.7                        |
| Mechanism identification status | Cơ chế ở mức model-based. Slope của mean drift chỉ gợi ý critical slowing down, attribution flickering dựa trên đối chứng tắt jump                                                           | Results tr. 2198–2199, Figs. 1, A1                               |
| Theoretical framework           | Scalar drift–diffusion–jump, Gaussian jump-size moments, nonparametric kernel regression                                                                                                                 | Approach tr. 2197, Eqs. (1–9)                                    |
| Dynamical model                 | Lake phosphorus model với recycling feedback và rời rạc hóa theo $\Delta$, surrogate continuous-time jump–diffusion                                                                                | Eqs. (1–2), (10–11)                                             |
| Model origin                    | Lake eutrophication model của Carpenter & Brock (2006), estimator nền từ Bandi & Nguyen và Johannes                                                                                                    | Approach/Methods tr. 2197–2198                                   |
| Model modifications             | Dùng phiên bản 1D, diffusion ở recycling và jump ở load, tắt $J_i$ cho ablation                                                                                                                   | Methods tr. 2197–2198, Eq. (10)                                  |
| State variables                 | $x$, phosphorus trong nước hồ, đơn vị $\mathrm{g\,m^{-2}}$                                                                                                                                       | Eq. (10), Methods tr. 2197–2198                                  |
| Observable variables            | Trực tiếp quan sát $x_{i\Delta}$, increment dùng cho estimator                                                                                                                                       | Eqs. (1–4), Supplement 1                                         |
| Attractor type                  | Nhánh phosphorus thấp/cao của deterministic recycling model, có chuyển nhanh khi forcing tăng                                                                                                        | Methods tr. 2198, Eq. (10), mô hình nền Carpenter & Brock 2006 |
| Control parameters              | Soil phosphorus $U$ trong mô phỏng, $\theta$ trong mô hình tổng quát                                                                                                                             | Eqs. (1–2), (10)                                                 |
| External forcing                | $U$ tăng tuyến tính 600 đến $1100\,\mathrm{g\,m^{-2}}$ trong 10.000 bước                                                                                                                        | Methods tr. 2198                                                  |
| Stochastic noise                | State-dependent Gaussian diffusion $\sigma_RSF(x)$ và jump Gaussian size $\sigma_J=0.05$, nominal $\lambda=0.1$. Mâu thuẫn dấu bất đẳng thức Eq. (10) cần xác minh                         | Eqs. (2), (10–11), §5.5                                         |
| Transition definition           | Catastrophic change khi driver tiến tới bifurcation, mô phỏng biểu hiện tăng mạnh phosphorus                                                                                                       | Approach tr. 2197, Methods tr. 2198                               |
| Transition criterion            | Lần đầu $x$ vượt $2\,\mathrm{g\,m^{-2}}$ để căn chỉnh, giữ 5.000 bước. Numerical critical driver là `Not reported`                                                                      | Methods tr. 2198                                                  |
| Analysis methodology            | Kernel moments bậc 1, 2, 4, 6, ratio 6/4, variance decomposition, Monte Carlo SD và SD:mean                                                                                                              | Eqs. (3–9), Figs. 1–2, Supplement 1                             |
| EWS / Predictors                | $\widehat\sigma_T$, $\widehat\sigma_D$, $\widehat\lambda$ và drift-related features, theo state                                                                                                     | Results tr. 2198–2199, Discussion tr. 2200                       |
| Validation strategy             | So với model truth, Monte Carlo uncertainty và ablation no-jump                                                                                                                                          | Fig. 1, Fig. A1, Results tr. 2198–2199                           |
| Evidence type                   | Numerical simulation và computational validation của bài, analytical results về estimator/sampling được dẫn                                                                                        | Approach tr. 2197, Results tr. 2198–2199, Discussion tr. 2200    |
| Evidence origin                 | Original cho mô phỏng và đối chứng. Secondary cho consistency theory và các ecological applications trước đó                                                                                   | Introduction tr. 2196, Results tr. 2198–2199                     |
| Main scientific findings        | Total SD có precision tương đối cao hơn. Drift bất định gần cutoff. Jump intensity ước lượng tăng khi tắt jump thật                                                                       | Figs. 1–2, A1                                                    |
| Main quantitative results       | 1.000 trajectory case chính, slope mean drift gần zero ở $x\approx1.9$, $\widehat\sigma_J=0.0374\pm0.0053$ có jump và $0.0177\pm0.00359$ khi tắt jump, các dải này dùng SD giữa lần lặp | Results tr. 2198–2199                                            |
| Authors' limitations            | Khó tách diffusion/jump gần threshold, drift kém chính xác, cần surrogate phù hợp và có thể cần preprocessing                                                                                 | Discussion tr. 2199–2201                                         |
| Alternative explanations        | Tác giả gán $\widehat\lambda$ tăng cho flickering. AI nêu thêm finite-step moment overlap, diffusion phụ thuộc state và bias gần biên                                                         | Results tr. 2198–2199, Eq. (7–9), §8                           |
| Author-identified research gaps | Ước lượng từ cấu trúc thật chưa biết, chọn sampling/bandwidth và dùng EWS khi nhiều nguồn variability cùng ảnh hưởng. Chưa có danh mục future work riêng                            | Discussion tr. 2199–2201                                         |
| Code availability               | `Bandi4d.r` cho estimator univariate, R 2.11.1 ghi trong header. Full simulation/MC code là `Not reported`                                                                                            | [Supplement 1](https://doi.org/10.6084/m9.figshare.3552168.v1)     |
| Data availability               | Raw trajectories là `Not reported`. Bộ sưu tập gồm Appendix A và Supplement 1                                                                                                                      | [Wiley Figshare](https://doi.org/10.6084/m9.figshare.c.3304260)    |
| Reproduction status             | Đã đọc phương trình, mã và hình. Chưa chạy reproduction                                                                                                                                        | §5.11                                                            |
| Research relevance              | Thiết kế EWS benchmark cho latent physiology, tách variance rate khỏi nguồn gây increment lớn và kiểm tra ảnh hưởng sampling                                                                   | §9–§10                                                         |

| Scenario         | Data-generating process                                    | Ground truth / kết quả cần nhớ                                                                                                                           | Source                    |
| ---------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------- |
| Diffusion + jump | Recycling multiplicative diffusion và Gaussian load jumps | $\sigma_J=0.05$, $\lambda=0.1$. $\widehat{\sigma}_T$ bám truth tốt hơn, $\widehat\lambda$ tăng và $\widehat{\sigma}_D$ thấp về phía cutoff | Eqs. (10–11), Figs. 1–2 |
| Không có jump  | Cùng drift và Brownian diffusion, $J_i=0$              | $\lambda_{\mathrm{true}}=0$, nhưng $\widehat\lambda$ tăng từ khoảng $x=1.7$. Ground-truth $\sigma_T=\sigma_D$                                    | Methods tr. 2198, Fig. A1 |

## 14. Personal Research Notes

Awaiting personal research notes.

## Revision History

- 2026-12-22 — Thay hồ sơ được lập từ PDF chỉ định nhầm bằng hồ sơ cho Carpenter & Brock (2011), đặt lại citation key và tên tệp, đối chiếu PDF, Appendix A và Supplement 1. Ghi mâu thuẫn điều kiện sinh jump, khác biệt công thức và mã, cùng giới hạn diễn giải flickering.
