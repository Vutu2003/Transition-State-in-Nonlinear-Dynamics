---
schema_version: "1.0"

paper_id: Dakos_2012_EarlyWarningMethods
title: "Methods for Detecting Early Warnings of Critical Transitions in Time Series Illustrated Using Simulated Ecological Data"
authors:
  - Vasilis Dakos
  - Stephen R. Carpenter
  - William A. Brock
  - Aaron M. Ellison
  - Vishwesha Guttal
  - Anthony R. Ives
  - Sonia Kéfi
  - Valerie Livina
  - David A. Seekell
  - Egbert H. van Nes
  - Marten Scheffer
year: 2012
journal: "PLoS ONE"
volume: "7"
issue: "7"
pages: "e41010"
doi: "10.1371/journal.pone.0041010"
url: "https://doi.org/10.1371/journal.pone.0041010"
pdf_path: "paper_methodology/1 Methods for Detecting Early Warnings of Critical\nTransitions in Time Series Illustrated Using Simulated\nEcological Data.pdf"

publisher_article_type: "Research Article"
article_type: hybrid
article_subtypes: [methodological, computational, narrative-synthesis]
classification_reason: "Bài hệ thống hóa các phương pháp EWS đã công bố và tạo bằng chứng tính toán riêng bằng hai chuỗi mô phỏng từ cùng một mô hình sinh thái. Đóng góp chính là hướng dẫn phương pháp qua đối chiếu thực hành, nên hồ sơ dùng cấu trúc Original Research."
classification_confidence: high

research_group: methodological
research_topics: [critical-transitions, tipping-theory, nonlinear-dynamics, nonlinear-time-series-analysis, mechanistic-modeling, dynamical-characterization, early-warning-signals, detection]
application_domains: [population-ecology, resource-harvesting]
phenomena: [critical-slowing-down, flickering, overexploitation, hysteresis, spectral-reddening]
tipping_mechanisms: [B-tipping, B-N-interaction]
theoretical_concepts: [saddle-node-bifurcation, bistability, basin-of-attraction, local-stability, stochastic-escape, state-dependent-noise, observation-error]
dynamical_models: [logistic-growth-with-saturating-harvest, stochastic-differential-equation, drift-diffusion-jump, time-varying-autoregression, threshold-autoregression, stochastic-potential]
research_methods: [rolling-window-analysis, gaussian-detrending, kendall-tau, detrended-fluctuation-analysis, spectral-analysis, conditional-heteroskedasticity, bds-test, kalman-filter, likelihood-ratio-test, arma-surrogates]

evidence_types: [numerical-simulation, computational-validation, statistical-inference, literature-synthesis]
evidence_origin: [original, secondary]

reading_status: unknown
reading_depth: unknown
note_status: source-checked
source_review_scope: "Đọc bản xuất bản PDF đủ 20 trang, đối chiếu Eqs. (1)–(8), Figs. 1–12, Tables 1–3, Discussion và references. Đối chiếu caption Figs. S1–S4 với PLOS. Tệp TIFF phụ trợ ngoài PDF chưa truy cập được. Kiểm tra metadata, kho mã và danh mục dữ liệu công khai. Chưa chạy tái lập."
human_verified: false

date_first_read: null
date_reviewed: "2026-12-16"
last_updated: "2026-12-16"
discovery_source: null
inclusion_reason: "Cung cấp benchmark minh họa để phân biệt dấu hiệu hồi phục chậm và đổi basin, cùng quy trình tiền xử lý, phân tích độ nhạy và xây dựng null model cho nghiên cứu cảnh báo chuyển trạng thái."

code_url: "https://github.com/earlywarningtoolbox/earlywarnings-R"
data_url: "https://github.com/earlywarningtoolbox/earlywarnings-R/tree/master/data"
supplementary_materials:
  - "https://doi.org/10.1371/journal.pone.0041010.s001"
  - "https://doi.org/10.1371/journal.pone.0041010.s002"
  - "https://doi.org/10.1371/journal.pone.0041010.s003"
  - "https://doi.org/10.1371/journal.pone.0041010.s004"
correction_or_erratum: null

tags: [fold-bifurcation, critical-slowing-down, flickering, surrogate-data, rolling-window, state-space]
---

# Dakos et al. (2012) — Methods for Detecting Early Warnings of Critical Transitions in Time Series Illustrated Using Simulated Ecological Data

## 01. Research Overview

Bài xây dựng quy trình nhận diện early-warning signals (EWS) từ một chuỗi quan sát khi người phân tích chưa biết driver hay phương trình sinh dữ liệu. Tác giả áp dụng các chỉ báo cho hai chuỗi sinh khối từ cùng mô hình khai thác tài nguyên có fold bifurcation. Chuỗi **critical slowing down (CSD)** minh họa sự hồi phục chậm trước khi sinh khối sụp xuống. Chuỗi **flickering** minh họa những lần chuyển qua lại giữa hai basin khi nhiễu mạnh hơn. Đây là hai điều kiện của cùng một hệ có fold. (Abstract, Methods, Datasets, Fig. 1.)

Trong ví dụ CSD, lag-1 autocorrelation tăng nhất quán trên lưới cửa sổ và bandwidth đã khảo sát. Trong ví dụ flickering, autocorrelation đã gần 1, standard deviation tăng rồi giảm, và threshold AR(3) nhận diện hai chế độ trên đoạn được chọn. Các kết quả cho thấy giá trị của việc so sánh chỉ báo theo hiện tượng động lực và kiểm tra cách chúng phụ thuộc vào tiền xử lý. Bằng chứng là kết quả tính toán trên một realization mỗi kịch bản, với kiểm định thống kê có điều kiện. (Results Steps 3–5, pp. 15–17, Discussion pp. 17–18.)

**Phân loại.** PLOS ghi *Research Article*. Knowledge base dùng **hybrid**, độ chắc chắn cao, theo cấu trúc Original Research. Methods và Table 1 tổng hợp theo chủ đề các chỉ báo đã công bố. Original evidence nằm ở Datasets, Results, Figs. 1–11 và Table 2. Fig. 12 và Table 3 chắt lọc bài học phương pháp từ các ví dụ và tài liệu nền. Phạm vi là numerical ecology. Sinh lý học xuất hiện như hướng ứng dụng. [PLOS ONE](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0041010)

**Phạm vi nguồn.** Toàn văn bản xuất bản ngày 17-07-2012, PLoS ONE 7(7), e41010. Số trang in 1–20 trùng chỉ số trang PDF. Đã đọc và kiểm tra hình, bảng chính, phương trình, caption phụ trợ và các references liên quan. Các TIFF S1–S4 là tệp ngoài PDF và chưa mở được trong phiên. Chưa xác minh được correction hoặc erratum chính thức. PDF giao có các đoạn tô sáng. Phần trích xuất dựa vào nội dung được xuất bản. [PLOS ONE](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0041010) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/22815897/)

## 02. Background and Motivation

Tipping point là ngưỡng mà một thay đổi tương đối nhỏ của điều kiện có thể dẫn đến chuyển dịch lớn. Động cơ của bài là driver và ngưỡng thường khó quan sát trực tiếp, trong khi các chỉ báo từ chuỗi đáp ứng có thể phản ánh sự suy giảm ổn định trước khi hệ chuyển trạng thái. Tại thời điểm công bố, đã có các ví dụ về autocorrelation trước biến đổi khí hậu, tăng variance trước tuyệt chủng hay chuyển dịch hệ thức ăn, và hồi phục chậm trong thí nghiệm. Đây là **secondary evidence** do Introduction dẫn từ các refs. [7–13]. (Introduction, pp. 1–2.)

Hai trở ngại mà tác giả xác định là thiếu dữ liệu có sampling thích hợp và thiếu quy trình chung để đối chiếu nhiều họ EWS. Dữ liệu thật bổ sung bất định về missingness, sampling interval, độ dài chuỗi và cơ chế của sự kiện. Mô phỏng cùng một hệ cho phép biết fold của mô hình và đưa các phương pháp về cùng bài toán quan sát sinh khối. (Introduction, p. 2, Datasets, p. 11.)

## 03. Research Problem and Contributions

**AI-derived interpretation từ Introduction, Methods và Results.** Khi chỉ quan sát một biến đáp ứng, những phương pháp nào cho thấy dấu hiệu hồi phục chậm, biến thiên tăng hoặc chuyển qua lại giữa các chế độ trong hai điều kiện mô phỏng? Kết luận nào còn đứng vững khi đổi preprocessing, window size, bandwidth hoặc null model?

- **Literature synthesis.** Table 1 phân chỉ báo thành metric-based và model-based, liên hệ chúng với trí nhớ, variability và flickering. Methods diễn giải nền tảng của từng họ. **Review methodology.** Đây là tổng hợp tường thuật phục vụ hướng dẫn phương pháp. Search strategy, tiêu chí sàng lọc và quy trình đánh giá chất lượng tài liệu đều *Not reported*. (Introduction, Methods, pp. 2–11.)
- **Original contribution.** Tác giả tạo hai chuỗi từ mô hình sinh thái đã có, phân tích khi chỉ dùng chuỗi sinh khối, đối chiếu cách các chỉ báo phản ứng, và minh họa kiểm tra độ nhạy cùng ý nghĩa thống kê. (Datasets, Results, Figs. 1–11, Table 2.)
- **Sản phẩm phương pháp.** Quy trình năm bước, bảng hướng dẫn theo loại chỉ báo và triển khai phần mềm để làm ví dụ thực hành. (Fig. 12, Table 3, Datasets p. 15.)

## 04. Theoretical Foundations

### Critical slowing down và thống kê cục bộ

Khung chung của bài là $dx=f(x,\theta)\,dt+g(x,\theta)\,dW_t$, với $f$ là deterministic drift, $g$ là biên độ nhiễu và $\theta$ là driver biến thiên chậm. Khi cân bằng hút tiến tới một fold, lực hồi phục cục bộ suy yếu. Nhiễu nhỏ tồn tại lâu hơn, nên hai mẫu liên tiếp giống nhau hơn và công suất có thể dịch về tần số thấp. Bài dùng ACF lag 1 hoặc hệ số AR(1) của chuỗi quanh trung bình để theo dõi hiệu ứng này. (Eq. (1), Methods, pp. 2–4, refs. [17–27].)

**Suy ra từ tuyến tính hóa, dùng cho diễn giải.** Với một cân bằng hút $x^*(c)$, đặt $\kappa=-\partial_x f(x^*,c)>0$. Khi có thể đóng băng $c$ trong một cửa sổ, dao động đủ nhỏ và diffusion gần hằng $g_*=g(x^*,c)$, mô hình cục bộ là OU. Khi lấy mẫu cách nhau $\Delta$ và xấp xỉ dừng,

$$
\rho_1 \simeq e^{-\kappa\Delta},\qquad
\operatorname{Var}(x)\simeq\frac{g_*^2}{2\kappa},\qquad
\kappa\simeq-\frac{\log\rho_1}{\Delta}.
$$

Do đó, lag-1 autocorrelation tiến tới 1 khi $\kappa\to0^+$ ở $\Delta$ cố định. Variance còn phụ thuộc $g_*$, đặc biệt với $g(x)=\sigma x$ của Eq. (8). Bản in p. 3 và Table 1 gọi cả $1/a_1$ là một dạng *return rate* và nêu $1-a_1$ như phần sai lệch mất đi mỗi bước. Cần đối chiếu định nghĩa của từng triển khai khi so sánh với tốc độ hồi phục $\kappa$ theo đơn vị thời gian.

### Flickering và thống kê hỗn hợp

Hai trạng thái hút có thể cùng tồn tại trong khoảng giữa hai fold. Nhiễu đủ mạnh đẩy quỹ đạo qua ranh giới basin và có thể đưa nó trở lại. Autocorrelation trên cả cửa sổ khi đó chịu ảnh hưởng của thời gian lưu, chuyển basin và khoảng cách hai mức sinh khối. (Fig. 1, Methods pp. 4–5, 9–11.)

**AI-generated interpretation.** Nếu một cửa sổ có tỷ lệ $p$ ở chế độ 1 và $1-p$ ở chế độ 2, phân rã theo chế độ cho
$\operatorname{Var}(X)=p v_1+(1-p)v_2+p(1-p)(\mu_1-\mu_2)^2$.
Thành phần cuối lớn khi hai chế độ cùng chiếm tỷ lệ đáng kể. Nó giảm khi một chế độ chiếm gần hết cửa sổ. Đây là một cách giải thích đỉnh rồi giảm của standard deviation trong Fig. 2H. Dấu skewness cũng phụ thuộc chế độ nào tạo phần đuôi hiếm của phân phối. (Results, pp. 15–16.)

### Các đại lượng dùng lại

- **Memory.** Trên chuỗi đã định tâm, $z_{t+1}=a_1z_t+\varepsilon_t$ là xấp xỉ AR(1). ACF lag 1 và $a_1$ trùng ở mức tổng thể dưới mô hình dừng AR(1). Spectral ratio so công suất tần số thấp và cao, còn spectral exponent được lấy từ log–log slope. DFA dùng $F(s)\propto s^\alpha$, với chỉ số trong bài được rescale để $\alpha=1.5$ trên thang gốc ứng với giá trị 1 trên thang báo cáo. Giá trị 1 là mốc diễn giải của ví dụ. (Methods, pp. 3–5, Fig. 3.)
- **Variability và hình dạng phân phối.** Standard deviation là căn của variance mẫu, $CV=SD/\bar z$ khi trung bình có ý nghĩa. Với $m_k$ là moment trung tâm bậc $k$, skewness chuẩn là $m_3/m_2^{3/2}$ và kurtosis theo dạng không trừ 3 là $m_4/m_2^2$. **To verify** khi tái lập. Công thức SD in ở p. 4 thiếu căn và công thức skewness in ở p. 5 thiếu lũy thừa phù hợp ở mẫu số. Kết quả trong hồ sơ lấy từ số liệu và nhãn hình của bài. (Methods pp. 4–5, Fig. 2.)
- **Regime inference.** Potential analysis dùng $dZ_t=-U'(Z_t)\,dt+\sigma\,dW_t$ với diffusion cộng tính. Theo cách hiểu nhất quán với Eq. (7) và các ví dụ bậc 2, 4, thế $U$ có bậc chẵn. Bản in gọi $dU/dz$ là đa thức potential bậc chẵn, trong khi đó là đạo hàm của $U$. Số well ước lượng từ chuỗi phụ thuộc vào độ phủ trạng thái và giả định của mô hình thế. (Eq. (7), Fig. 9, pp. 11, 17.)

## 05. Research Methodology

### 5.1. Overall Research Workflow

Tác giả tạo chuỗi từ hai thiết lập của Eq. (8), thêm measurement error, rồi dùng riêng chuỗi đáp ứng để chạy năm bước. (Datasets pp. 11, 14–15, Results Steps 1–5, Fig. 12.)

1. **Preprocessing.** Chọn miền phân tích, kiểm tra missingness và khoảng lấy mẫu. Dùng 970 điểm của CSD tới gần sự kiện đã biết, giữ toàn bộ 10.000 điểm flickering vì khó chốt thời điểm dịch chuyển. Chuỗi đều và đủ mẫu theo thiết lập của bài. Dùng $\log(z+1)$ cho các quan sát gần 0 và chuẩn hóa ở các phương pháp cần thiết.
2. **Filtering và detrending.** Gaussian smoothing cho ví dụ rolling metrics CSD, detrending tuyến tính cho DFA, AR residuals cho CH. Kiểm tra nhạy với việc khử xu thế quá mạnh.
3. **Probing.** Ước lượng metric-based và model-based EWS, chọn phép xử lý theo mục tiêu từng phương pháp như bảng ở §5.8.
4. **Sensitivity.** Thay đổi bandwidth và window size cho ba rolling metrics của CSD, thay đổi window size cho DFA trên cả hai chuỗi.
5. **Significance.** So rolling trend với surrogate null, dùng bootstrap BDS và kiểm định CH, hoặc so likelihood/AIC cho AR state-space. Bài mô tả thêm Monte Carlo error estimation cho DDJ và các lựa chọn null ở Table 3.

### 5.2. Base Model or Dataset

Mô hình logistic growth với khai thác bão hòa có nguồn từ May [45] và Noy-Meir [46]. Eq. (8) thêm nhiễu quá trình tỷ lệ với sinh khối.

$$
dx_t=\left[r x_t\left(1-\frac{x_t}{K}\right)-c(t)\frac{x_t^2}{x_t^2+h^2}\right]dt+\sigma x_t\,dW_t.
$$

$x_t$ là sinh khối, $r$ là growth rate, $K$ là carrying capacity, $h$ là half-saturation constant, $c(t)$ là grazing rate và $\sigma$ là hệ số diffusion. Observable là $x_{\mathrm{obs},t}=x_t+\sigma_{\mathrm{obs,err}}\eta_t$, với Gaussian observation error được đưa vào cả hai chuỗi. Đơn vị phân tích là trajectory, mỗi kịch bản một realization, với time step của mô phỏng. Đơn vị vật lý của sinh khối, $c$ và thời gian *Not reported*. (Eq. (8), Fig. 1, Datasets pp. 11, 14–15, Discussion p. 18.)

**Đối chiếu giải tích từ Eq. (8).** Với $x>0$, nhánh cân bằng thỏa $c(x)=r(1-x/K)(x^2+h^2)/x$. Giải $dc/dx=0$ với $r=h=1$ và $K=10$ cho $F_1\approx(x,c)=(4.7813,2.6044)$ và $F_2\approx(1.1378,1.7872)$. Các tọa độ này được tính khi lập hồ sơ. Bài báo cáo $c\approx2.604$ tại fold thuận và vẽ fold nghịch. Trong khoảng hai fold, nhánh sinh khối cao và thấp đều hút, phân cách bởi nhánh không ổn định. Khi $c$ giảm, nhánh thấp còn tồn tại tới $F_2$, tạo hysteresis. (Fig. 1A, p. 3, Datasets p. 14.)

### 5.3. Model Assumptions

- **Paper-reported.** Một quan sát sinh khối theo thời gian, forcing tuyến tính, một mô hình phi tuyến đã biết có fold, nhiễu trắng nhân theo trạng thái, một thành phần inflow có tương quan thời gian trong flickering, và measurement noise Gaussian ở cả hai kịch bản. Chuỗi phân tích có khoảng cách lấy mẫu đều và không thiếu điểm. (Fig. 1, Datasets, Step 1.)
- **AI-generated interpretation.** CSD metrics dễ diễn giải về ổn định khi một chế độ chiếm ưu thế trong cửa sổ và driver thay đổi đủ chậm so với hồi phục. Gần fold, thời gian hồi phục tăng, nên độ tách thang thời gian cần được kiểm tra lại. DDJ, threshold AR và potential analysis đều thêm giả định riêng về quá trình quan sát và cơ chế sinh chuỗi. (Eqs. (2)–(7), Discussion p. 18.)
- Giá trị chính xác của $x_0$, $i_0$, seed và cấu hình solver hoặc bước tích phân nội bộ *Not reported* trong Datasets pp. 11, 14–15. Fig. 1 cho thấy quỹ đạo khởi đầu gần chế độ sinh khối cao.

### 5.4. Model Construction and Modification

| Component | Original structure | Modification | Scientific purpose | Source |
|---|---|---|---|---|
| Deterministic drift | Tăng trưởng logistic và harvesting bão hòa, refs. [45–46] | Giữ dạng drift và dùng $r=h=1$, $K=10$ | Tạo cấu trúc ổn định có ground truth với hai fold | Eq. (8), Fig. 1A, pp. 11, 14 |
| Grazing driver | $c$ là control parameter của frozen system | Tăng tuyến tính $1\to2.6771$ trong hai số bước khác nhau | Dịch cân bằng về fold thuận | Fig. 1B–C, p. 14 |
| Process noise | Eq. (8) dùng diffusion $\sigma x$ | Dùng $\sigma=0.03$ cho CSD, $\sigma=0.15$ và red-noise inflow cho flickering | Minh họa dao động nội basin và chuyển qua lại giữa basin | Datasets, pp. 14–15 |
| Observation model | State $x_t$ là sinh khối | Thêm Gaussian error với $\sigma_{\mathrm{obs,err}}=0.1$ ở cả hai chuỗi | Mô phỏng sai số đo tách khỏi động lực quá trình | Datasets, p. 15 |

Inflow trong flickering được in dưới dạng $i_{t+1}=[(1-1/T)i_t+\beta\eta_t]x_t$, với $T=20$ là tham số thang mất tương quan và $\beta=0.07$ là độ lệch chuẩn của thành phần sai số chuẩn theo mô tả tác giả. Cách cập nhật inflow vào bước tích phân của Eq. (8), quy ước thời gian và khởi tạo cần đối chiếu implementation gốc nếu tái tạo đúng trajectory. (Datasets, p. 14, ref. [49].)

### 5.5. Research and Experimental Design

| Scenario | Forcing và số bước | Process noise | Đo và miền phân tích | Mục đích |
|---|---|---|---|---|
| CSD | $c:1\to2.6771$, 1.000 bước | $\sigma=0.03$ | $\sigma_{\mathrm{obs,err}}=0.1$. Lấy đến bước xấp xỉ 970, cửa sổ mặc định 485 điểm cho Fig. 2 | Theo dõi động lực quanh nhánh sinh khối cao khi tiến về fold |
| Flickering | $c:1\to2.6771$, 10.000 bước | $\sigma=0.15$, thêm red-noise inflow với $T=20$ và $\beta=0.07$ | $\sigma_{\mathrm{obs,err}}=0.1$. Giữ 10.000 điểm, cửa sổ mặc định 5.000 điểm cho Fig. 2. TAR dùng đoạn 7.200–7.700, $n=500$ theo bài | Quan sát chuyển basin lặp lại và sự dịch chuyển thời gian lưu về chế độ khai thác quá mức |

Nguồn thiết lập là Fig. 1, Datasets pp. 14–15 và Results Steps 1, 3. Tốc độ tăng $c$ theo mỗi bước và cấu trúc nhiễu cùng thay đổi giữa hai ví dụ. So sánh độ nhạy của hai phương pháp trên cùng một chuỗi khác với so sánh nhân tố sinh dữ liệu giữa hai chuỗi. ARMA surrogates là baseline thống kê cho ba metric CSD, không phải một control trajectory cơ chế của hệ sinh thái. (Step 5, p. 17.)

### 5.6. Transition Definition and Criteria

| Mốc | Định nghĩa và cách sử dụng | Nguồn |
|---|---|---|
| Ngưỡng lý thuyết | Fold thuận $F_1$ ở $c\approx2.604$, nơi cân bằng sinh khối cao biến mất trong hệ xác định đóng băng tham số. $F_2$ là ngưỡng phục hồi khi hạ $c$. | Eq. (8), Fig. 1A, pp. 11, 14 |
| Sự kiện quan sát, CSD | Sinh khối sụp sang chế độ khai thác quá mức vào khoảng bước 970. Bài dùng mốc đó để chọn đoạn phân tích. Quy tắc tự động chọn điểm sụp *Not reported*. | Fig. 1B, Datasets p. 14, Step 1 p. 15 |
| Sự kiện quan sát, flickering | Quỹ đạo chuyển chế độ nhiều lần. Bài giữ toàn bộ record do thời điểm chuyển hẳn khó xác định. Persistence criterion, ground-truth time cho chuyển vĩnh viễn và lead time *Not reported*. | Fig. 1C, Step 1 p. 15, pp. 15–17 |
| Ngưỡng từ model fit | Threshold AR(3) dùng ngưỡng $c_{\mathrm{TAR}}=0.1$ trên thang sinh khối đã log-transform và chuẩn hóa, quyết định chế độ theo giá trị trễ. Đây là tham số fit trên đoạn 7.200–7.700. | Eqs. (6a–b), Fig. 8, p. 16 |
| Mốc chỉ báo | $\lambda=1$ trong AR và chỉ số DFA rescale gần 1 là mốc diễn giải về ổn định hoặc nonstationarity. $P=0.1$ trong Fig. 4 là ngưỡng kiểm định CH. | Figs. 3–4, 7, pp. 15–16 |

### 5.7. Mechanism Investigation

- **B-tipping.** Eq. (8) và Fig. 1A xác định mẫu hình saddle-node trong deterministic skeleton. CSD case giữ quỹ đạo gần nhánh hút cao tới sát vùng fold. Dấu hiệu từ lag-1 autocorrelation, DFA và time-varying AR phù hợp với suy yếu hồi phục cục bộ. (Fig. 1A–B, Figs. 2–3, 7.)
- **B–N interaction, nhãn diễn giải của hồ sơ.** Với cùng fold và forcing, case flickering có các lần vượt basin dưới nhiễu mạnh và inflow có nhớ. Evidence hỗ trợ vai trò của noise-driven switching trong hệ có driver. Thiết kế chưa tách tác động riêng của mức $\sigma$, inflow đỏ và ramp, nên chưa xác định được tỷ lệ đóng góp của từng thành phần vào lần chuyển cuối. (Fig. 1A, C, Datasets pp. 14–15.)
- *Noise-induced transition* trong đoạn lý thuyết DDJ ở p. 7 chỉ sự đổi dạng phân phối dừng do diffusion và dùng nghĩa chuyên biệt của ref. [37]. Mô phỏng flickering của bài minh họa stochastic escape giữa basin trong một hệ có fold. R-tipping và pure N-tipping ở tham số cố định chưa được kiểm tra bằng đối chứng riêng. (Methods p. 7, Discussion p. 18.)

### 5.8. Mathematical and Computational Methods

| Method | Scientific purpose | Implementation logic | Assumptions | Source |
|---|---|---|---|---|
| Rolling ACF(1), AR(1), SD, skewness | Theo dõi memory, biên độ và bất đối xứng | Cửa sổ chồng lấn 50% chuỗi. So CSD raw và Gaussian residuals với bandwidth 10% chiều dài, flickering raw và log-standardized. Dùng Kendall’s $\tau$ cho trend | Sampling đều, cửa sổ đủ dài và preprocessing bảo toàn động lực cần đo | Fig. 2, Step 3 pp. 15–16 |
| Spectral analysis | Theo dõi spectral reddening và cấu trúc ở nhiều lag | Ước lượng phổ, slope hoặc tỉ số công suất thấp/cao. Wavelet hiển thị phân bố công suất theo thời gian và scale | Sampling hỗ trợ dải tần quan tâm. Cần xét trend và rìa chuỗi khi đọc phổ | Table 1, Methods pp. 3–4, Figs. S1–S4 |
| DFA | Đo thay đổi memory trên nhiều scale | Rolling window 50%, linear detrending. Đánh giá trend và độ nhạy theo window size | Fit power law cần dải scale phù hợp và đủ mẫu. Methods nêu trên 100 điểm để ước lượng vững | Eq. ở p. 4, Fig. 3, pp. 16–17 |
| Conditional heteroskedasticity (CH) | Phát hiện cụm variability | Trong cửa sổ 10%, chọn AR($p$) theo AIC. Hồi quy residual bình phương theo lag 1. So $nR^2$ với $\chi^2_1$, theo xấp xỉ nêu trong Methods | Phụ thuộc mean model và cỡ cửa sổ. Nhiều phép thử rolling tạo kết quả phụ thuộc | Methods p. 5, Fig. 4, p. 16 |
| BDS | Chẩn đoán cấu trúc sót lại trong residuals | Log-transform, lấy sai phân hoặc residuals của AR(1), GARCH(0,1). Thử embedding dimension 2, 3, bán kính $\epsilon=0.5,0.75,1$ lần SD. Dùng 1.000 bootstrap iterations | Null là i.i.d. residuals. Bác bỏ phù hợp với nhiều nguồn phụ thuộc hoặc nonstationarity | Methods pp. 5–6, Table 2, p. 16 |
| Nonparametric DDJ | Tách drift, diffusion, jump và variability có điều kiện | Fit toàn chuỗi phân tích đã log-transform. Dùng smoothing phi tham số cho moment có điều kiện. Vẽ theo thời gian và sinh khối | Cần sampling đủ dày, đủ quan sát tại miền trạng thái quan tâm và bandwidth phù hợp | Eqs. (2)–(3), Figs. 5–6, pp. 7, 16–17 |
| Time-varying AR($p$) | Ước lượng persistence biến thiên theo thời gian | Fit CSD đã log-transform và chuẩn hóa với $p=1,2,3$. So mean-only varying với mean và AR coefficients varying. Ước lượng state-space bằng Kalman likelihood, dùng AIC và LRT | Xấp xỉ tuyến tính cục bộ, Gaussian observation error, tham số thay đổi kiểu random walk | Eqs. (4a–b), (5), Fig. 7, pp. 7–9, 16 |
| Threshold AR($p$) | Phát hiện hai chế độ trong đoạn flickering | Fit hai AR cùng bậc $p=1,2,3$, chọn chế độ theo lag-1 so với ngưỡng, đưa measurement error vào observation equation. So AIC giữa bậc và LRT với AR một chế độ | Cần lặp lại switching và đủ quan sát trong mỗi chế độ của đoạn đã chọn | Eqs. (5), (6a–b), Fig. 8, pp. 9–11, 16 |
| Potential analysis | Ước lượng số well từ mật độ quan sát | Dùng chuỗi raw, quét từ cửa sổ 10 điểm tới nửa chuỗi, đọc số well theo time và window size | Mô hình thế 1D với noise cộng tính. Ước lượng nhạy khi trạng thái hiếm hoặc cửa sổ gộp nhiều giai đoạn | Eq. (7), Fig. 9, pp. 11, 17 |
| Sensitivity và ARMA surrogates | Đánh giá độ vững và độ bất thường của rolling trend dưới null | Quét window 25–75% chiều dài với bước 10 điểm, bandwidth 5–200 với bước 20 theo mô tả bài. Fit ARMA theo AIC trên CSD residuals, tạo 1.000 chuỗi cùng độ dài, lặp metric và $\tau$ | Null cụ thể là fitted linear stationary process. P-value phụ thuộc null và cấu hình detrending | Figs. 10–11, Steps 4–5 p. 17 |

Trong time-varying AR, trạng thái động lực $x_t$ được quan sát qua $x_t^*=x_t+a_t$, với $a_t$ Gaussian. Eqs. (4a–b) biểu diễn $x_t=b_0(t-1)+\sum_{i=1}^p b_i(t-1)[x_{t-i}-b_0(t-1)]+\varepsilon_t$ và $b_i(t)=b_i(t-1)+w_i(t)$. Tác giả dùng inverse characteristic root $\lambda$ để theo dõi động lực cục bộ, với $\lambda=b_1$ trong AR(1). Để kiểm định thành phần phương sai tại biên 0, bài dùng xấp xỉ hỗn hợp 50:50 của $\chi^2_{q-1}$ và $\chi^2_q$ khi hai mô hình khác nhau $q$ thành phần phương sai. (Eqs. (4a–b), (5), pp. 7–9.)

DDJ xấp xỉ $dX_t=\mu\,dt+\sigma_D\,dW_t+dJ_t$. $\lambda_J$ là jump intensity, xác suất có jump trong $dt$ xấp xỉ $\lambda_Jdt$, và $\sigma_Z^2$ là jump variance. Quan hệ $\sigma_D^2=\sigma_T^2-\lambda_J\sigma_Z^2$ tách diffusion variance khỏi total variance. Conditional variance là moment có điều kiện bậc hai trừ bình phương moment bậc nhất. Sự tách các đại lượng này là cơ sở của giả thuyết phân biệt thay đổi drift và diffusion. Jump fit là thành phần của mô hình thống kê thay thế. (Eqs. (2)–(3), p. 7, ref. [16].)

### 5.9. Data Analysis, Detection and Prediction

Phân tích là **retrospective diagnostic**. CSD được cắt theo sự kiện đã thấy, Gaussian detrending thực hiện trên đoạn được chọn, DDJ dùng toàn đoạn phân tích, và TAR fit trên cửa sổ flickering được chọn sau khi có record. Cửa sổ trượt mô tả $EWS(t)$ và có thể dùng làm thành phần của quy trình chạy theo thời gian. Trong bài, các giá trị fit là bằng chứng về dynamics hoặc regimes trong record. Dữ liệu sẵn có ở mỗi thời điểm ra quyết định kiểu pseudo-real-time chưa được quy định. (Steps 1–3, Figs. 2, 5–8.)

Threshold AR và potential analysis phát hiện các chế độ mà quỹ đạo đã tới. Chúng có thể gợi ý nguy cơ chuyển hẳn về sau. Bài không báo cáo event forecast theo horizon, detector threshold được hiệu chuẩn, train/test split, time-to-event fit, lead-time distribution, FPR/FNR hay AUC. Kết quả surrogate là kiểm định xu thế ở một trajectory dưới null chọn trước hoặc theo cấu hình phân tích. (Methods p. 11, Steps 4–5, Discussion.)

### 5.10. Validation Strategy

Bằng chứng có ba thành phần. **Cấu trúc mô hình** được xác định từ deterministic diagram và parameters với fold đã biết. **Numerical illustration** đối chiếu diễn tiến EWS trên hai chuỗi cùng hệ, dùng hướng thay đổi dự kiến và tính nhất quán giữa các cấu hình làm tiêu chí thực hành. **Statistical inference** gồm ARMA surrogate null, BDS bootstrap, CH và so sánh AR likelihood. Kết quả ý nghĩa thống kê có phạm vi là phép kiểm định và null đã dùng. (Fig. 1, Tables 2–3, Figs. 10–11, Steps 3–5.)

Độ tái hiện giữa nhiều realizations, khả năng dự báo prospective và empirical validity vẫn là câu hỏi mở. Step 5 nói tới Monte Carlo error estimation cho DDJ theo ref. [16]. Các panel DDJ trong bài trình bày đường ước lượng điểm. (Figs. 5–6, pp. 17–18.)

### 5.11. Reproducibility

- **Môi trường paper-reported.** Chuỗi sinh bằng GRIND trên MATLAB R2011a. Phần lớn EWS chạy bằng R 2.12.0 và gói earlywarnings. DFA/potential dùng MATLAB với Fortran/C kernels và shell scripts được tác giả nêu là có thể yêu cầu. Time-varying AR và threshold AR chạy bằng MATLAB, với implementation được dẫn sang supporting information của Ives & Dakos [38]. (Datasets, p. 15.) [R-Forge](https://earlywarnings.r-forge.r-project.org/) · [Ives & Dakos](https://doi.org/10.1890/ES11-00347.1)
- **Mã đã xác minh vị trí.** Kho GitHub là bản phát triển của toolbox đi sau bài. README cho biết potential analysis trong kho dựa trên implementation khác. CRAN chuyển gói vào archive ngày 17-06-2025. Phiên xử lý này kiểm tra danh mục và metadata, chưa kiểm tra tương đương giữa code hiện nay và code tạo từng hình năm 2012. [GitHub](https://github.com/earlywarningtoolbox/earlywarnings-R) · [CRAN archive entry](https://cran.r-project.org/package=earlywarnings)
- **Dữ liệu đã xác minh vị trí.** Kho gói có foldbif.rda. Tài liệu gói mô tả 970 quan sát $x$ từ mô hình khai thác được dùng trong bài. Tình trạng công khai của chuỗi flickering 10.000 điểm đầy đủ và bản CSD 1.000 điểm nguyên gốc còn *To verify*. [Danh mục dữ liệu GitHub](https://github.com/earlywarningtoolbox/earlywarnings-R/tree/master/data) · [Tài liệu foldbif](https://rdrr.io/rforge/earlywarnings/man/foldbif.html)
- **Điểm cần đối chiếu khi tái lập.** $x_0$, $i_0$, seed, solver, quy ước $\Delta t$ và chèn red-noise inflow, lịch lấy mẫu so với bước tích phân, định nghĩa return rate, thiết lập DDJ smoothing và đuôi kiểm định skewness. Chi tiết chính xác của grid bandwidth cũng cần đối chiếu giữa Step 4 và mã. (Datasets, Steps 4–5, Figs. 10–11.)
- **Reproduction status.** Chưa chạy tái lập bài trong phiên. Nghiệm fold tính trực tiếp từ Eq. (8) ở §5.2 là phép đối chiếu xác định riêng.

## 06. Results and Scientific Evidence

### Main Results

1. **CSD.** Lag-1 autocorrelation tăng ở cả chuỗi raw và Gaussian residuals. Standard deviation cũng tăng với cấu hình minh họa, song có thể đổi dấu trend khi bandwidth rất nhỏ. Skewness giảm, với bằng chứng yếu dưới ARMA null. DFA tăng và time-varying AR(1) cho xu thế tăng rõ hơn AR(3) ở inverse characteristic root. DDJ cho conditional variance, total variance và jump intensity tăng trong khi diffusion giảm. (Figs. 2–5, 7, 10–11, Steps 3–5.)
2. **Flickering.** Sau khoảng bước 2.000, các lần chuyển trạng thái trở nên thường xuyên hơn. Lag-1 autocorrelation vốn cao. Standard deviation tăng tới khoảng bước 8.000 rồi giảm khi thời gian lưu ở mức sinh khối thấp chiếm ưu thế. Skewness tăng vì những lần trở lại mức cao ở cuối chuỗi trở nên hiếm. DDJ theo thời gian dao động mạnh, trong khi đồ thị theo sinh khối cho thấy cấu trúc rõ hơn ở vùng giữa hai trạng thái. (Figs. 1C, 2F/H/J, 6, pp. 15–16.)
3. **Phát hiện regime.** Threshold AR(3) mô tả đoạn flickering được chọn tốt hơn mô hình AR(3) một chế độ. Potential analysis chủ yếu trả một well, đôi khi hai well ở CSD với cửa sổ lớn, và nhiều well ở cuối chuỗi flickering. Số well lớn là dấu hiệu potential khó xác định theo thảo luận của tác giả. (Figs. 8–9, pp. 16–17.)
4. **Kiểm tra tính nhất quán.** CH có ý nghĩa ở một phần CSD và thường xuyên hơn trong flickering với ngưỡng minh họa $P=0.1$. BDS bác bỏ i.i.d. trên hầu hết cấu hình, với ngoại lệ cụ thể ở GARCH(0,1) của flickering khi embedding dimension bằng 2. BDS rolling cho kết quả thiếu nhất quán, theo tác giả. (Fig. 4, Table 2, p. 16.)

### Original Figure and Table Analysis

| Hình hoặc bảng | Trục, biến và điều kiện | Quan sát và kết luận được hỗ trợ |
|---|---|---|
| Fig. 1, p. 3 | (A) $c$ theo trục ngang, sinh khối theo trục dọc, nhánh hút màu cyan/vàng, ranh giới basin nét đứt, $F_1/F_2$ ở hai đầu vùng bistable. (B–C) time, sinh khối xanh dương trục trái, $c$ xanh lá trục phải | (A) cho ground truth về fold và hysteresis. (B) đi gần nhánh cao đến khi sụp. (C) đổi qua lại giữa các miền sinh khối dưới noise mạnh hơn |
| Fig. 2, p. 4 | Time và sinh khối, residuals hoặc log-standardized series. (E–J) dùng cùng lưới thời gian và hai thang dọc cho một số panel. Đen là raw, xanh dương là transformed/residuals, đỏ là Gaussian trend ở A | (E, G, I) cho CSD. (F, H, J) cho flickering. Cần dùng từng thang dọc khi so biên độ. $\tau$ cao ở Fig. 2F trên raw đi kèm biên độ thay đổi nhỏ vì ACF ở mức cao |
| Figs. 3–4, pp. 5–6 | Fig. 3 vẽ DFA theo time và phân bố $\tau$ khi đổi cửa sổ. Fig. 4 vẽ CH trong cửa sổ 10%, vạch đỏ là $P=0.1$ | DFA có trend dương ở cả hai chuỗi, flickering dao động quanh hoặc vượt 1. CH thành cụm rõ hơn gần cuối CSD và xuất hiện xuyên suốt phần được ước lượng ở flickering |
| Figs. 5–6, pp. 8–9 | DDJ từ chuỗi log-transform. (B–E) vẽ conditional variance, total variance, diffusion và jump intensity theo time. (F–I) theo biomass trên thang dùng khi fit | CSD cho trend theo thời gian rõ hơn ở Fig. 5 và vùng đáng chú ý khoảng log biomass 1.6–1.8 theo Results. Flickering có đỉnh ở các đường variance/jump theo biomass. **To verify.** Fig. 6F–I hiển thị xấp xỉ 1.5–2.3 và đỉnh quanh 1.8, trong khi p. 16 mô tả biến thiên theo biomass từ 2 về 0 và nêu hai mức log-biomass gần 0 và 2. Cần đối chiếu thang và miền fit trước khi lấy ngưỡng số |
| Figs. 7–8, p. 10 | Fig. 7A–B là fit AR(1)/AR(3) trên CSD, Fig. 7C–D vẽ $\lambda$ và đường ngang 1. Fig. 8 dùng thang chuẩn hóa, đoạn 7.200–7.700, legend phân biệt fit, regime mean và ngưỡng | Tendencies của $\lambda$ rõ hơn với AR(1). Fig. 8 mô tả switching thực sự có trong đoạn đã chọn. Tham chiếu “Fig. 6D” về AR(3) trong p. 16 cần đọc cùng panel AR(3) là Fig. 7D. Tiêu đề caption Fig. 7 nhắc cả hai dataset, bốn panel đều hiển thị CSD |
| Fig. 9, p. 11 | Trục ngang time, trục dọc window size, màu là số well từ 1 đến $>5$ | Một well chiếm phần lớn vùng khả dụng. Nhiều well ở cuối flickering cho thấy độ nhạy của density/potential estimate. Bản đồ mô tả regimes hiện diện trong các cửa sổ |
| Figs. 10–11, pp. 12–13 | Trục ngang rolling-window size, trục dọc Gaussian bandwidth. Màu ở Fig. 10 là $\tau$, Fig. 11 là $P$ dưới ARMA null. Histogram Fig. 10 gộp $\tau$ theo lưới, Fig. 11 dùng 1.000 surrogate ở cấu hình minh họa | Trend ACF mạnh trên lưới. SD nhạy với bandwidth nhỏ. Skewness âm trong Fig. 10E–F và có $P$ cao trong Fig. 11E–F. **To verify.** Marker Fig. 11F nằm phía $\tau$ dương, trong khi Fig. 2I ghi $\tau=-0.475$ sau detrending. Bài không giải thích cách đổi dấu hoặc đuôi kiểm định cụ thể cho panel này. Giữ $P=0.8$ theo Step 5 |
| Fig. 12, p. 14 | Flowchart nối time series, preprocessing, hai họ EWS, sensitivity và significance. Nét đứt chỉ các tương tác với driver, monitoring, measurement error và external variability | Tổng hợp quy trình và các yếu tố ảnh hưởng cách diễn giải |
| Tables 1–3, pp. 2, 7, 14 | Table 1 gắn phương pháp với hiện tượng, Table 2 cho BDS statistic theo preprocessing, embedding và $\epsilon$, Table 3 nêu hướng dẫn preprocessing, sensitivity và significance | Table 1 và 3 dùng để chọn và rà soát phương pháp. Table 2 cho thấy kết luận BDS phụ thuộc preprocessing và embedding đối với flickering |
| Figs. S1–S4, captions pp. 18–19 | S1–S2 lần lượt liệt kê rolling metrics của CSD đã lọc và raw. S3 so spectral densities/exponent, S4 minh họa wavelet cho hai chuỗi | Phạm vi kiểm tra gồm caption và mô tả của bài. Tệp TIFF *Not accessible* trong phiên. [PLOS Supporting Information](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0041010) |

### Quantitative Results

| Result | Value | Unit | Conditions | Source |
|---|---|---|---|---|
| Fold thuận và sụp trong CSD | $c\approx2.604$, sụp khoảng $t=970$ | Grazing rate, bước mô phỏng | Ngưỡng $c$ của hệ xác định. Mốc $t$ từ một stochastic trajectory | Fig. 1A–B, pp. 14–15 |
| Rolling $\tau$, CSD raw / Gaussian residuals | ACF $0.911/0.944$, SD $0.939/0.705$, skewness $-0.436/-0.475$ | Kendall’s $\tau$ | 485 điểm/cửa sổ, Gaussian bandwidth 10% chiều dài cho residuals | Fig. 2E/G/I, p. 15 |
| Rolling $\tau$, flickering raw / log-standardized | ACF $0.937/0.618$, SD $0.208/0.636$, skewness $0.969/0.978$ | Kendall’s $\tau$ | 5.000 điểm/cửa sổ. SD của cả hai đường đổi xu thế cuối chuỗi | Fig. 2F/H/J, pp. 15–16 |
| Thay đổi hình dạng chuỗi flickering | Các excursion rõ hơn sau khoảng 2.000, SD đạt vùng đỉnh khoảng 8.000 | Bước mô phỏng | Một chuỗi 10.000 điểm. Các mốc mô tả diễn tiến trong record | Figs. 2B/H, 6, pp. 15–16 |
| CH | Cửa sổ 10%, $P=0.1$ | Tỷ lệ chiều dài record, ngưỡng kiểm định | Dùng AR residuals trong các cửa sổ của cả hai chuỗi | Fig. 4, p. 16 |
| BDS trên GARCH(0,1) residuals, flickering | $m=2$: $1.087,\ 0.974,\ 0.820$ không đánh dấu significant. $m=3$: $3.472,\ 3.389,\ 3.155$ với $P=0.001$ | BDS statistic, $P$ | Mỗi bộ theo $\epsilon/SD=0.5,\ 0.75,\ 1$. $B=1.000$ bootstrap | Table 2, p. 16 |
| Time-varying AR tại CSD | LRT mean + dynamics so với mean-only là $37.1,\ 44.3,\ 46.1$ theo $p=1,2,3$, mọi $P<0.0001$. $\Delta$AIC cho $p=2,3$ là $2.2758,\ 0.8059$ so với $p=1$ | LRT statistic, $\Delta$AIC | CSD log-standardized, LRT theo xấp xỉ được bài dùng | Fig. 7, p. 16 |
| Trend inverse characteristic root | $\tau=0.736$ AR(1), $\tau=0.164$ AR(3) | Kendall’s $\tau$ | CSD, AR(3) đôi lúc cho $\lambda>1$ | Fig. 7C–D, p. 16 |
| Threshold AR trên flickering | $c_{\mathrm{TAR}}=0.1$, LRT $27.79$, $P<0.0001$ cho TAR(3) so AR(3). $\Delta$AIC của TAR(1), TAR(2) so TAR(3) là $36.67,\ 1.75$ | Biomass log-standardized, LRT statistic, $P$, $\Delta$AIC | Đoạn 7.200–7.700, $n=500$ theo báo cáo | Fig. 8, p. 16 |
| Surrogates cho trend CSD | ACF $P<0.025$ trên lưới và $P\le0.001$ ở cấu hình minh họa. SD $P=0.073$. Skewness $P=0.8$ | $P$ | 1.000 ARMA surrogates mỗi cấu hình. $P$ của SD và skewness ở cấu hình minh họa | Fig. 11, p. 17 |

### Claim–Evidence Mapping

| Scientific claim | Supporting evidence | Evidence type | Evidence origin | Source location |
|---|---|---|---|---|
| Hệ sinh thái mô hình hóa có fold thuận và hysteresis | Deterministic bifurcation diagram và phương trình mô hình | Numerical/model analysis | Original application của mô hình kế thừa | Eq. (8), Fig. 1A, p. 14 |
| Lag-1 autocorrelation của chuỗi CSD tăng và vững với lựa chọn cửa sổ/bandwidth trong lưới đã xét | $\tau$ raw/residuals, sensitivity map và surrogate null | Numerical simulation, statistical inference | Original | Figs. 2E, 10A–B, 11A–B |
| Đổi chế độ thường xuyên cho mẫu hình variance/SD khác hồi phục chậm quanh một nhánh | Oscillations giữa mức sinh khối và đỉnh rồi giảm của SD trong flickering | Numerical simulation | Original | Figs. 1B–C, 2G–H, pp. 15–16 |
| Fitted threshold AR phân biệt hai chế độ trên đoạn flickering được chọn | Regime means, lag threshold, AIC và LRT đối chiếu AR | Computational validation, statistical inference | Original | Fig. 8, p. 16 |
| BDS chẩn đoán phụ thuộc sót lại và nhạy với mô hình residual | Bootstrap theo embedding và preprocessing, ngoại lệ GARCH trong flickering | Statistical inference | Original | Table 2, p. 16 |
| Nhiều họ memory metrics phản ánh CSD gần bifurcation khi các giả định phù hợp | Lập luận dựa trên hồi phục cục bộ, AR và phổ. Bài tổng hợp refs. [17–27] | Literature synthesis | Secondary | Methods pp. 3–4, Table 1 |
| Đã có bằng chứng thực nghiệm của từng EWS ở nghiên cứu trước | Thí nghiệm hệ thức ăn và phép đo hồi phục được dẫn tại refs. [10], [13] | Controlled experiment được bài dẫn | Secondary | Introduction pp. 1–2 |

### Scope of Mechanism Verification

Cơ chế fold có ground truth ở mô hình xác định. Sụp sinh khối gần fold và crossing giữa các basin có evidence mô phỏng, với hai trajectory điển hình. Fit AR, DDJ, BDS và potential cung cấp dấu hiệu thống kê tương thích với các hiện tượng. Cơ chế của một chuỗi thật còn có thể bị giải thích bởi thay đổi noise, measurement error, forcing nhanh, mean drift, autocorrelated input hoặc dynamics ẩn. Bài không cung cấp proof tổng quát về khả năng các chỉ báo xác định cơ chế chỉ từ chuỗi quan sát. (Fig. 1, Methods pp. 5–11, Discussion pp. 17–18.)

## 07. Discussion and Authors' Limitations

- Tác giả kết luận hiệu quả của một chỉ báo phụ thuộc loại dữ liệu và tiền xử lý. Họ đề xuất nhìn nhiều họ chỉ báo cùng lúc, ví dụ tăng external noise có thể làm variance tăng trong khi các memory metrics ít thay đổi trong trường hợp được họ nêu. Họ cũng ghi nhận khả năng báo động giả và bỏ sót vẫn tồn tại. (Discussion pp. 17–18, Table 3.)
- Hai ví dụ là single realizations của một mô hình và một biến. Tác giả đề xuất đánh giá trên nhiều realizations, blind-test nhiều bộ dữ liệu và áp dụng toàn bộ framework cho dữ liệu thật. Tác giả cũng đề xuất khảo sát các transition khác và ngoại lệ khi forcing nhanh hơn phản ứng của hệ. (Discussion p. 18.)
- Kiến thức về measurement error, noise và driver có thể cải thiện model-based estimates và null models. Tác giả đề cập hướng generalized modeling, dynamic linear modeling, high-frequency monitoring, multivariate indicators và spatial indicators khi có thêm dữ liệu. (Discussion p. 18, refs. [23], [28], [38], [55–62].)

## 08. Critical Evaluation

**AI-generated interpretation.**

- **Chất lượng đối chiếu.** Việc biết cấu trúc mô hình và áp dụng nhiều phép phân tích lên cùng chuỗi giúp liên hệ hiện tượng quan sát với động lực có ground truth. Giá trị suy luận cơ chế bị giới hạn bởi việc tăng đồng thời số bước, biên độ noise và red inflow từ CSD sang flickering. Một thiết kế nhân tố sẽ cần nhiều seed và thay đổi riêng từng thành phần. (Fig. 1, Datasets.)
- **Mốc sự kiện ảnh hưởng cửa sổ và diễn giải.** Cutoff gần 970 là quyết định retrospective. Fig. 9 hiển thị footprint cửa sổ thu hẹp ở hai mép chuỗi, nên prospective use cần xác minh căn chỉnh window và dùng dữ liệu quá khứ tại thời điểm báo động. Fit TAR trên đoạn giàu switching trả lời câu hỏi nhận diện regime ở chính đoạn đó. (Figs. 8–9, Steps 1, 3.)
- **Chứng cứ thống kê phụ thuộc giả thuyết.** ARMA surrogates kiểm tra độ bất thường trước một baseline stationary tuyến tính đã fit. Khả năng phân biệt với noise có phương sai đổi theo thời gian, red-noise input hoặc nonlinear stable null còn bỏ ngỏ. Phân phối surrogate cũng cần chứa bước chọn cấu hình nếu window/bandwidth được tối ưu từ chính dữ liệu. Nhiều chỉ báo memory khai thác cùng cấu trúc tương quan, nên mức đồng thuận giữa chúng có thể tương quan. (Figs. 2–3, 10–11, Steps 4–5.)
- **Khả năng chuyển giao.** Threshold AR và potential analysis mô tả mẫu hình chuyển mức. Dữ liệu thật có thể tạo mẫu hình tương tự do ngoại lực có nhiều chế độ, proxy phi tuyến hoặc thay đổi quy trình đo. Cần thêm driver, định nghĩa baseline và observation model để gắn mẫu hình với basin của hệ. BDS rejection hoặc DDJ jump estimate chỉ nên được diễn giải theo giả định từng phương pháp. (Methods pp. 5–11, Discussion p. 18.)
- **Khả năng tái lập.** Chuỗi CSD 970 điểm và kho toolbox tạo điểm bắt đầu xác minh. Các sai khác ký hiệu và trình bày trong §§04, 05.11, 06 cần được kiểm tra trên mã gốc trước khi lấy làm đặc tả triển khai. Các kết quả đã được dùng theo điều kiện và vị trí mà bài báo cáo. (Figs. 2, 6–7, 10–11, Datasets.)

## 09. Scientific and Methodological Insights

- Phân biệt **local recovery** quanh một attractor và **basin switching** trên toàn cửa sổ. Cùng một metric tăng có thể đến từ cả hai, trong khi quá trình một chế độ dần chiếm hầu hết quan sát có thể làm SD giảm sau đỉnh. (Figs. 1–2, §04.)
- Tách ba vai trò của threshold trong thiết kế nghiên cứu. Ngưỡng $c$ của mô hình xác định đánh dấu fold. Ngưỡng của TAR phân regime trên thang quan sát. Ngưỡng báo động phải được định nghĩa cho một bài toán đánh giá hiệu năng. Các mốc này phục vụ ba câu hỏi khác nhau. (Fig. 1A, Fig. 8, Steps 4–5.)
- Giữ cả kiểm tra **robustness** và **significance**. Bản đồ $\tau$ cho biết dấu và biên độ xu thế đổi ra sao khi chọn preprocessing. Bản đồ $P$ cho biết xu thế bất thường thế nào dưới null cụ thể. Hai bài toán có thể đưa đến đánh giá khác nhau trên cùng metric, như skewness của CSD. (Figs. 10–11.)

## 10. Relevance to My Research

**AI-generated interpretation cho hướng Mechanistic Modeling and Early-Warning Indicators of Physiological State Transitions.** Bài phù hợp làm proof of concept phương pháp cho *Nonlinear Time Series Analysis of Biomedical Signals*. Discussion nêu nhịp hô hấp như một ứng dụng tiềm năng. Bằng chứng trực tiếp của bài đến từ tài nguyên sinh thái mô phỏng. (Discussion p. 18.)

- **Chuyển giao mô hình.** Bắt đầu từ một latent state gắn với một cơ chế sinh lý có thể biện minh, rồi đặc tả observable $y_t=h(x_t)+\varepsilon_t$. Ví dụ, nếu câu hỏi về chuyển chế độ hô hấp có định nghĩa độc lập, có thể khảo sát liệu persistence tăng trong một chế độ hay hỗn hợp nhiều chế độ mới giải thích được EWS. Cần driver hoặc tín hiệu đồng bộ để hỗ trợ nhận diện cơ chế.
- **Câu hỏi ứng viên.** Khi cùng quan sát một dấu hiệu tăng ACF hoặc SD, phương pháp nào phân biệt được loss of local stability với chuyển regime lặp lại, thay đổi nhiễu đo và external forcing? Có thể xây dựng benchmark gồm ổn định, tiến về fold, stochastic switching và các baseline nhiễu đơn thuần.
- **Thiết kế đánh giá.** Chốt sự kiện và horizon theo cơ chế hoặc annotation, phát chỉ báo từ sample quá khứ, hiệu chuẩn ngưỡng trên tập phát triển, và kiểm tra ở các trajectory hoặc đối tượng độc lập. Báo cáo lead time theo mốc sự kiện, tỷ lệ báo động giả theo đơn vị thời gian, missed events và độ nhạy theo coverage, sampling và SNR. Đây là mở rộng đề xuất, chưa được kiểm chứng trong bài.
- **Yêu cầu dữ liệu.** Cần đủ điểm theo thang hồi phục, nhiều lần chuyển và các khoảng baseline, xử lý artifact/missingness, ranh giới giữa trạng thái thật và biến thiên do cảm biến, cùng đánh giá uncertainty giữa đối tượng. DDJ cần sampling đủ dày, còn switching models cần quan sát đủ lâu ở mỗi regime. (Methods pp. 7–11, Step 1, Discussion.)

## 11. Literature Connections

| Nguồn | Lý do đọc | Tình trạng đối chiếu |
|---|---|---|
| Robert M. May (1977), *Thresholds and breakpoints in ecosystems with a multiplicity of stable states* | Nền cho multiplicity, fold và hysteresis của mô hình sinh thái, ref. [45] | Xác minh metadata và phạm vi tại publisher. Chưa đọc toàn văn. [Nature](https://www.nature.com/articles/269471a0) |
| Imanuel Noy-Meir (1975), *Stability of Grazing Systems: An Application of Predator-Prey Graphs* | Nguồn mô hình grazing và phân tích cân bằng, ref. [46] | Đối chiếu trang đầu và các đoạn liên quan trong bản lưu học thuật. [Bản lưu UCF](https://sciences.ucf.edu/biology/d4lab/wp-content/uploads/sites/23/2024/08/Noy-Meir-1975.pdf) |
| Stephen R. Carpenter và William A. Brock (2011), *Early warnings of unknown nonlinear shifts: a nonparametric approach* | Nguồn DDJ, conditional variance và uncertainty bằng Monte Carlo, ref. [16] | Kiểm tra metadata, abstract và đoạn Methods liên quan. [Ecology](https://doi.org/10.1890/11-0716.1) |
| Anthony R. Ives và Vasilis Dakos (2012), *Detecting dynamical changes in nonlinear time series using locally linear state-space models* | Nguồn time-varying và threshold AR state-space. Ref. [38] trong PDF ghi *in press*. Ấn bản chính thức là Ecosphere 3(6), 58 | Đối chiếu metadata, abstract và đoạn mô tả model. Chưa chạy code bổ trợ. [Ecosphere](https://doi.org/10.1890/ES11-00347.1) |
| Timothy M. Lenton, Valerie N. Livina, Vasilis Dakos, Egbert H. van Nes và Marten Scheffer (2012), *Early warning of climate tipping points from critical slowing down: comparing methods to improve robustness* | Hướng dẫn kiểm tra preprocessing, window size và comparison of memory metrics, ref. [27] | Xác minh metadata và đoạn hướng dẫn robustness. [Bản lưu PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3261433/) |
| Vasilis Dakos, Egbert H. van Nes và Marten Scheffer (2013), *Flickering as an early warning signal* | Nghiên cứu tiếp theo tập trung vào đổi basin dưới nhiễu mạnh và cách diễn giải tín hiệu flickering | Kiểm tra metadata và abstract. Chưa đọc toàn văn trong phiên. [Wageningen University & Research](https://research.wur.nl/en/publications/flickering-as-an-early-warning-signal/) |
| Carl Boettiger và Alan Hastings (2012), *Quantifying limits to detection of early warning for critical transitions* | Mở rộng đánh giá từ một xu thế minh họa sang ROC, false alarms và missed detections | Liên kết hồ sơ sẵn có. Không rà soát lại toàn văn trong phiên này. [Hồ sơ knowledge base](Boettiger_2012_LimitsToEarlyWarningDetection.md) |

## 12. Future Investigation

- **Tác giả đề xuất.** Dùng nhiều realizations, blind tests trên nhiều dataset và real-world time series. Khảo sát các loại transition khác, measurement noise, driver và thông tin multivariate hoặc spatial. (Discussion p. 18.)
- **AI gợi ý cho tái lập.** Dùng foldbif 970 điểm để tái tạo Fig. 2E/G/I và hai lưới Figs. 10–11, ghi rõ định nghĩa AR(1), SD, skewness, alignment, bandwidth grid, ARMA order và đuôi kiểm định. Sau khi xác minh dữ liệu gốc hoặc đặc tả GRIND, tái tạo riêng flickering và kiểm tra Figs. 6, 8, 9 với các đoạn được định nghĩa trước.
- **AI gợi ý cho benchmark.** Giữ $c(t)$ và quy trình quan sát giống nhau khi thay $\sigma$ hoặc red-noise inflow. Sau đó quét ramp speed ở các mức noise cố định, chạy nhiều seeds, gắn nhãn first escape, số lần quay lại và persistent transition. Đo độ tin cậy theo lead time và so với baseline stable có colored noise. Thiết kế này cho phép kiểm tra giả thuyết cơ chế thay vì dựa vào độ giống của EWS.

## 13. Systematic Data Extraction

| Extraction field | Extracted information | Source location |
|---|---|---|
| Article type | Hybrid, methodological/computational chính, kèm narrative synthesis. Publisher ghi Research Article | PLOS metadata, Introduction, Methods, Datasets, Results |
| Study design | Hai worked examples sinh thái mô phỏng, một realization mỗi scenario, cùng mô hình nền. Có sensitivity và kiểm định hậu nghiệm | Datasets pp. 11, 14–15, Discussion p. 18 |
| Research problem | Nhận diện dấu hiệu tiếp cận chuyển trạng thái từ response time series khi driver hoặc cơ chế khó quan sát | Abstract, Introduction pp. 1–2 |
| Research objectives | Hệ thống hóa EWS, đối chiếu ứng xử trên hai chuỗi, cung cấp quy trình thực hành và toolbox | Abstract, Table 1, Fig. 12 |
| Application domain | Population ecology, harvested resource và overexploitation | Eq. (8), Fig. 1 |
| Investigated phenomenon | Critical slowing down, flickering, hysteresis và shifted resource biomass | Fig. 1, Figs. 2–3 |
| Tipping mechanism | Fold-driven B-tipping ở deterministic skeleton, noise-driven basin switching trong hệ tiến về fold, phân loại B–N interaction ở hồ sơ | Fig. 1, Datasets, §5.7 |
| Mechanism identification status | Fold định vị từ mô hình. CSD và basin switching được minh họa bằng mô phỏng, chưa kiểm định nhận diện nguyên nhân ngoài mô hình | Eq. (8), Fig. 1, Discussion |
| Theoretical framework | Ổn định cục bộ, bifurcation, hysteresis, stochastic dynamics và moment/spectral diagnostics | Eqs. (1)–(8), Methods |
| Dynamical model | Logistic growth trừ saturated harvest, thêm multiplicative diffusion. Flickering thêm red-noise inflow | Eq. (8), Datasets pp. 11, 14–15 |
| Model origin | May (1977), Noy-Meir (1975), red-noise construction dẫn Hasselmann (1976) | Refs. [45–46], [49], Datasets |
| Model modifications | Linear grazing ramp, hai mức process noise, thêm red inflow ở flickering và measurement error ở cả hai | Datasets pp. 14–15 |
| State variables | Sinh khối $x_t$, thành phần inflow có nhớ $i_t$ ở flickering | Eq. (8), p. 14 |
| Observable variables | $x_{\mathrm{obs},t}$ và các dạng residual/log-standardized dùng trong phân tích | Datasets p. 15, Steps 1–3 |
| Attractor type | Các equilibria hút sinh khối cao và thấp của frozen deterministic system, phân cách bởi nhánh không ổn định trong vùng bistability | Fig. 1A, Eq. (8) |
| Control parameters | Grazing rate $c(t)$, $r=h=1$, $K=10$ | Eq. (8), pp. 14–15 |
| External forcing | Tăng $c$ tuyến tính từ 1 đến 2.6771, trong 1.000 hoặc 10.000 bước | Fig. 1B–C, p. 14 |
| Stochastic noise | $\sigma x\,dW$, $\sigma=0.03/0.15$, red inflow flickering $T=20$, $\beta=0.07$, observation SD $=0.1$ cả hai | Eq. (8), pp. 14–15 |
| Transition definition | Sụp từ nhánh sinh khối cao tới chế độ khai thác quá mức. Flickering là nhiều lần đổi basin trước khi chế độ thấp chiếm ưu thế | Fig. 1, Steps 1, 3 |
| Transition criterion | Fold thuận $c\approx2.604$, sụp quan sát gần bước 970 cho CSD. Mốc persistent transition của flickering và rule tự động *Not reported*. $c_{\mathrm{TAR}}=0.1$ là ngưỡng fit | Fig. 1, Fig. 8, Datasets, Step 1 |
| Analysis methodology | Preprocessing, detrending, hai họ EWS, sensitivity, significance. So AR models bằng Kalman likelihood, AIC và LRT | Fig. 12, Steps 1–5 |
| EWS / Predictors | ACF/AR(1), spectrum, DFA, SD/CV, skewness/kurtosis, CH, BDS, DDJ, time-varying AR, threshold AR và số well | Table 1, Figs. 2–9, S1–S4 |
| Validation strategy | Known fold trong mô hình, đối chiếu mẫu hình, sensitivity, BDS bootstrap, CH test, ARMA surrogates và model comparison | Fig. 1, Table 2, Figs. 7–11, Steps 4–5 |
| Evidence type | Numerical simulation, computational comparison, conditional statistical inference và literature synthesis | Datasets, Results, Methods/Table 1 |
| Evidence origin | Original cho hai trajectory và worked analyses. Secondary cho lý thuyết/phương pháp và các ví dụ ngoài bài | Datasets, Results, Introduction, Table 1, refs. [6–16] |
| Main scientific findings | ACF vững trong ví dụ CSD. Flickering cho SD tăng rồi giảm, TAR phát hiện hai regime trên đoạn chọn. Robustness phụ thuộc chỉ báo và điều kiện | Figs. 2, 8, 10–11, Discussion |
| Main quantitative results | CSD $\tau_{\mathrm{ACF}}=0.911/0.944$ raw/residuals và surrogate $P\le0.001$ ở cấu hình minh họa. TAR(3) so AR(3) có LRT $27.79$, $P<0.0001$ | Figs. 2E, 8, 11, pp. 15–17 |
| Authors' limitations | Single realization mỗi kịch bản, chỉ một biến mô phỏng, phụ thuộc preprocessing và null, nguy cơ báo động giả/bỏ sót | Steps 4–5, Discussion pp. 17–18 |
| Alternative explanations | Noise, nonstationarity, mean drift, misspecified residual model, measurement/sampling và external forcing | Steps 1–3, Methods BDS, Discussion p. 18 |
| Author-identified research gaps | Multi-realization reliability, blind tests, empirical validation và transition mechanisms khác | Discussion p. 18 |
| Code availability | R toolbox đã xác minh vị trí, archive CRAN. MATLAB state-space xem ref. [38]. GRIND source configuration và DFA/potential kernels đúng phiên bản *To verify* | Datasets p. 15, §5.11 |
| Data availability | foldbif.rda 970 điểm có trong toolbox. Hai chuỗi gốc đầy đủ *To verify* | §5.11, thư mục data của toolbox |
| Reproduction status | Chưa chạy tái lập. Đã kiểm tra phương trình, hình bảng và tính nghiệm fold từ drift | §§5.2, 5.11 và 06 |
| Research relevance | Benchmark phương pháp cho EWS sinh lý, phân biệt local recovery, regime switching và observation noise. Liên hệ sinh lý là đề xuất | Discussion p. 18, §10 |

### Trích xuất theo scenario

| Scenario | Reference event hoặc mốc | Kết quả đại diện | Giới hạn diễn giải | Source |
|---|---|---|---|---|
| CSD, 1.000 bước | Fold $c\approx2.604$, sụp gần bước 970, phân tích đến 970 | Rolling ACF tăng trên grid. SD phụ thuộc bandwidth. Skewness không có ý nghĩa dưới surrogate null đã chọn | Cutoff dựa trên record quan sát. Một realization | Figs. 1B, 2E/G/I, 7, 10–11 |
| Flickering, 10.000 bước | Switches lặp lại, excursion thường xuyên hơn sau khoảng 2.000, SD đạt đỉnh khoảng 8.000 | ACF gần 1, SD đổi xu thế, threshold AR nhận diện hai chế độ trên đoạn 7.200–7.700 | Chưa quy định thời điểm persistent transition, TAR chỉ dùng đoạn chọn | Figs. 1C, 2F/H/J, 6, 8–9 |

## 14. Personal Research Notes

Awaiting personal research notes.

## Revision History

- **2026-12-16** — Tạo hồ sơ, phân loại hybrid theo đóng góp chính về phương pháp và mô phỏng, đối chiếu full text, hình bảng, metadata và nguồn phần mềm. Ghi phạm vi truy cập các hình phụ trợ và chi tiết cần xác minh khi tái lập.
