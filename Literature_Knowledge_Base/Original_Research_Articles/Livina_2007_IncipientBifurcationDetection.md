---
schema_version: "1.0"

paper_id: Livina_2007_IncipientBifurcationDetection
title: "A modified method for detecting incipient bifurcations in a dynamical system"
authors:
  - V. N. Livina
  - T. M. Lenton
year: 2007
journal: "Geophysical Research Letters"
volume: "34"
issue: "3"
pages: "L03712"
doi: "10.1029/2006GL028672"
url: "https://doi.org/10.1029/2006GL028672"
pdf_path: "paper_methodology/2 A modified method for detecting incipient bifurcations in a dynamical system.pdf"

publisher_article_type: null
article_type: original_research
article_subtypes: [methodological, computational, observational]
classification_reason: "Bài sửa degenerate fingerprinting bằng DFA, hiệu chuẩn và đối chiếu trên AR(1), áp dụng vào mô phỏng GENIE-1 và tạo phân tích mới trên chuỗi cổ nhiệt GISP2 đã công bố. Đóng góp chính là phương pháp và bằng chứng tính toán trong bài toán khí hậu."
classification_confidence: high

research_group: methodological
research_topics: [critical-transitions, tipping-theory, nonlinear-dynamics, nonlinear-time-series-analysis, dynamical-characterization, early-warning-signals, detection, prediction]
application_domains: [climate-dynamics, ocean-circulation, paleoclimatology]
phenomena: [critical-slowing-down, short-scale-persistence, thermohaline-circulation-collapse, younger-dryas-termination]
tipping_mechanisms: [unspecified]
theoretical_concepts: [local-stability, recovery-rate, linearization, unit-root, long-range-temporal-correlation, scaling-crossover]
dynamical_models: [AR-1, GENIE-1-C-GOLDSTEIN]
research_methods: [degenerate-fingerprinting, lag-1-autocorrelation, detrended-fluctuation-analysis, rolling-window-analysis, polynomial-regression]

evidence_types: [analytical-result, numerical-simulation, computational-validation, observational-evidence]
evidence_origin: [original, secondary]

reading_status: unknown
reading_depth: unknown
note_status: source-checked
source_review_scope: "Đọc đủ 5 trang bản xuất bản, gồm §§1–4, Eqs. (1)–(2), Figs. 1–3, captions và References. Đối chiếu metadata với AGU/Wiley và UEA, nguồn GISP2 với NOAA/NCEI. PDF không có bảng hay phụ lục. Chưa xác minh được code, đầu ra năm run GENIE-1, supplement hay erratum riêng. Chưa chạy tái lập."
human_verified: false

date_first_read: null
date_reviewed: "2026-12-21"
last_updated: "2026-12-21"

discovery_source: null
inclusion_reason: "Cung cấp một EWS dựa trên DFA ở thang ngắn, benchmark AR(1) để đối chiếu với ACF và hai ví dụ cho thấy cách gán mốc cửa sổ ảnh hưởng đến diễn giải cảnh báo sớm."

code_url: null
data_url: "https://doi.org/10.25921/36sb-3355"
supplementary_materials: []
correction_or_erratum: null

tags: [critical-slowing-down, DFA1, ACF, calibration, trailing-window, irregular-sampling]
---
# Livina & Lenton (2007) — A modified method for detecting incipient bifurcations in a dynamical system

## 01. Research Overview

Livina và Lenton sửa **degenerate fingerprinting** để theo dõi mức độ dai dẳng của dao động từ một chuỗi đơn biến. Khi mode hồi phục chi phối suy yếu, nhiễu để lại dấu vết lâu hơn. Phương pháp gốc theo dõi lag-1 autocorrelation sau khi khử xu thế tuyến tính và gộp dữ liệu. Bản sửa đo slope DFA1 trên một dải thang ngắn rồi đổi slope sang **DFA-propagator** $\zeta$ bằng hiệu chuẩn thực nghiệm trên AR(1). (§§2.1–2.4, PDF trang 2–3.)

**Paper-reported.** Trên AR(1) dài 20.000 điểm, hai propagator cho kết quả gần nhau sau hiệu chuẩn. Trên GENIE-1, $\zeta$ tăng quanh giai đoạn sụp đổ hoàn lưu, với một kink gần mốc ~38.000 năm mô hình. Trên chuỗi nhiệt độ tái dựng GISP2, $\zeta$ tăng và đạt khoảng 1 quanh cuối Younger Dryas. GENIE-1 dùng cửa sổ gán ở cuối, còn GISP2 dùng cửa sổ gán ở giữa. Evidence gồm mô phỏng và phân tích tính toán mới của tác giả, cùng dữ liệu quan sát do nghiên cứu trước xây dựng. (§2.5, §3, Figs. 1–3.)

**Phân loại.** Original research, độ chắc chắn cao, lưu ở Original Research Articles. Đóng góp trung tâm là sửa estimator, hiệu chuẩn và áp dụng vào hai chuỗi khí hậu. UEA lập chỉ mục bài dưới loại *Article*. Nhãn loại cụ thể trên giao diện publisher là *To verify*, nên trường tương ứng để trống. [University of East Anglia](https://research-portal.uea.ac.uk/en/publications/a-modified-method-for-detecting-incipient-bifurcations-in-a-dynam/)

**Phạm vi nguồn.** Bản xuất bản công bố ngày 15-02-2007, *Geophysical Research Letters* 34(3), article L03712. Đã đọc đủ 5 trang, đối chiếu hiển thị Eqs. (1)–(2), Figs. 1–3 cùng captions và đọc References. Bản giao gồm văn bản chính, hình và tài liệu tham khảo. Chưa xác minh được supplement hoặc correction/erratum riêng. Vị trí trích dẫn theo trang PDF và đoạn [1]–[26] của bài. [PDF được giao](<../../paper_methodology/2%20A%20modified%20method%20for%20detecting%20incipient%20bifurcations%20in%20a%20dynamical%20system.pdf>) · [AGU/Wiley](https://agupubs.onlinelibrary.wiley.com/doi/abs/10.1029/2006GL028672) · [University of East Anglia](https://research-portal.uea.ac.uk/en/publications/a-modified-method-for-detecting-incipient-bifurcations-in-a-dynam/)

## 02. Background and Motivation

Năm 2007, các mô hình khí hậu cho thấy khả năng tồn tại ngưỡng sụp đổ của Atlantic thermohaline circulation (THC) nhưng khác nhau về khoảng cách đến ngưỡng. Phân tích bifurcation từ phương trình phù hợp khi biết mô hình động lực. Với chuỗi quan sát, tác giả dùng các dao động để ước lượng khả năng hồi phục. Optimal fingerprinting trong §1 phục vụ phát hiện và quy kết biến đổi do forcing. Degenerate fingerprinting của Held và Kleinen (2004) khai thác decay rate của mode chậm để nghiên cứu khoảng cách động lực đến ngưỡng. Đây là bối cảnh từ các nghiên cứu trước. (§1 [2]–[6], §2.1 [11].)

Baseline ACF trong bài dùng aggregation để giảm ảnh hưởng của nhiễu và mode nhanh. Việc gộp làm giảm số lượng quan sát khả dụng, đặc biệt trong chuỗi ngắn. Xu thế và persistence trong chuỗi khí hậu cũng ảnh hưởng đến cách đọc ACF. Tác giả đề xuất DFA để tính một slope trên dải thang ngắn sau detrending cục bộ và giữ chuỗi ở độ phân giải ban đầu. (§§2.1–2.3.)

## 03. Research Problem and Contributions

**AI-derived interpretation** từ §§2–3. Bài khảo sát ba câu hỏi.

1. Slope DFA1 ở thang ngắn biến đổi thế nào khi hệ số AR(1) tiến gần biên unit root, và có thể chuyển slope sang thang của ACF-propagator bằng cách nào?
2. Hai estimator khác nhau thế nào trên chuỗi AR(1) dài và ngắn khi biết $c$ đã dùng để sinh dữ liệu?
3. Chỉ báo thu được có biểu hiện gì quanh collapse của GENIE-1 và bước ấm lên trong GISP2, nơi ACF kèm aggregation gặp hạn chế về độ dài?

**Paper-reported.** Đóng góp gồm hiệu chuẩn đa thức từng đoạn $\alpha(c)$, so sánh hai propagator trên dữ liệu tổng hợp và tính chuỗi $\zeta$ cho hai ứng dụng khí hậu. §4 đề xuất khả năng dùng cho prognosis trong tương lai. Kết quả chính đánh giá ước lượng persistence và dấu hiệu quanh những mốc chuyển trạng thái đã biết. (§§2.4–2.5, §§3–4.)

## 04. Theoretical Foundations

### Hồi phục cục bộ và AR(1)

Thời gian hồi phục dài lên khi tốc độ suy giảm của một nhiễu loạn nhỏ giảm. Trong xấp xỉ cục bộ của bài,

$$
y_{n+1}=c\,y_n+\sigma\eta_n,\qquad c=e^{-\kappa\Delta t},
$$

với $y_n$ là dao động đơn biến, $\eta_n$ là Gaussian white noise, $\sigma$ là biên độ nhiễu, $\kappa$ là decay rate của mode chậm và $\Delta t$ là khoảng lấy bước dùng trong mô hình giảm chiều. Trong AR(1) dừng với $0<c<1$, ACF lý thuyết ở lag nguyên $s$ là $C(s)=c^s$. Do đó $\kappa=-\ln(c)/\Delta t$ và $c\to1$ khi $\kappa\to0^+$. Với $c=1$ và innovation khác không, quá trình là random walk. $c=1$ là biên tính dừng của mô hình cục bộ. Một bifurcation của hệ gốc cần thêm bằng chứng về ổn định và cấu trúc nghiệm. (§2.1 [8]–[10], §2.3 [16], Fig. 1a–b.)

### DFA1 ở thang ngắn

DFA đo cách biên độ dao động còn lại sau detrending thay đổi theo kích thước đoạn. Từ chuỗi $x_i$, tạo profile $Y$ bằng tổng tích lũy. Chia profile thành các đoạn $\nu$ không chồng lấn dài $s$ và fit đa thức $y_\nu(i)$ bậc $k$ trong từng đoạn. DFA1 dùng $k=1$. Eq. (1) của bài là

$$
F^2(\nu,s)=\frac{1}{s}\sum_{i=1}^{s}
\left[Y((\nu-1)s+i)-y_\nu(i)\right]^2 .
$$

Lấy trung bình $F^2(\nu,s)$ qua các đoạn rồi lấy căn để có $F(s)$. Eq. (2) mô tả scaling $F(s)\propto s^\alpha$ khi có power-law scaling. Ước lượng $\alpha$ bằng hồi quy $\log F(s)$ theo $\log s$ trên dải khoảng 10–100 đơn vị thời gian trong thí nghiệm AR(1). DFA bậc $k$ loại thành phần trend đa thức bậc $k-1$ trong chuỗi gốc theo mô tả của bài. Trong chế độ scaling tương ứng, $\beta=2\alpha-1$ với $S(f)\propto f^{-\beta}$. Với chuỗi **dừng** có $C(s)\propto s^{-\gamma}$ và $0<\gamma<1$, $\alpha=1-\gamma/2$. White noise cho $\alpha\approx0.5$ và random walk cho $\alpha\approx1.5$. (§2.2 [13]–[15], §2.3 [16]–[18], Eqs. (1)–(2), Figs. 1a–b.)

**AI-generated interpretation.** AR(1) dừng với $c<1$ có decay hàm mũ. Khi $c$ gần 1, thời gian hồi phục theo số bước $-1/\ln(c)$ dài lên và một dải thang hữu hạn có thể mang đặc trưng gần random walk. $\alpha$ trên dải 10–100 vì vậy là slope hiệu dụng phụ thuộc dải fit. Với power-law ACF dừng, $\gamma\to0^+$ cho $\alpha\to1^-$ theo quan hệ ở trên. Giá trị $\alpha\approx1.5$ thuộc mốc random walk phi dừng trong benchmark. (§2.2 [15], §2.3 [16], Fig. 1.)

## 05. Research Methodology

### 5.1. Overall Research Workflow

1. Dùng AR(1) làm mô hình giảm chiều và xác định $c$ sinh dữ liệu để làm chuẩn. (§2.1, §2.4, Fig. 1c.)
2. Tính slope DFA1 trên dải thang ngắn, fit $\alpha$ theo $c$ rồi đảo fit để thu $\zeta$ từ $\widehat{\alpha}$. Đối chiếu $\zeta$ với ACF-propagator qua mô phỏng AR(1). (§§2.2–2.5.)
3. Tính $\zeta$ trong các cửa sổ trượt trên chuỗi overturning GENIE-1 và nhiệt độ GISP2. Đọc xu hướng và chỗ đổi dạng theo mốc collapse hoặc warming quan sát trên chuỗi. (§3, Figs. 2–3.)

### 5.2. Base Model or Dataset

| Scenario | Mô hình hoặc dữ liệu và đơn vị phân tích                                                                                                                                               | Trạng thái, observable và động lực                                                                                                                                                                                                                                                                                           | Nguồn                                                                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| AR(1)    | Một realization của $y_{n+1}=c y_n+\sigma\eta_n$, $c$ cố định trong mỗi chuỗi.                                                                                                         | Observable là $y_n$. Phần tất định có fixed point $y=0$ hút với $0\le c<1$. Khi có nhiễu, benchmark mô phỏng chuỗi dừng cho $c<1$, với random walk làm giới hạn tham chiếu.                                                                                                                             | §§2.1, 2.3–2.5, Fig. 1                                                               |
| GENIE-1  | Năm trajectory của C-GOLDSTEIN, ghép đại dương GOLDSTEIN 3D với Energy–Moisture Balance atmosphere model (EMBM) và sea ice. Dùng bộ tham số *traceable* của Lenton et al. (2006). | Cực đại hằng năm của Atlantic meridional overturning stream function $q$ (Sv). Hình cho thấy trạng thái hoàn lưu mạnh và sau đó $q$ giảm nhanh về gần 0. Phương trình đầy đủ, state vector, equilibrium branches, eigenvalues và loại bifurcation là *Not reported* cho thiết lập chạy này. | §3 [22], Fig. 2a, References                                                           |
| GISP2    | Một Greenland ice-core paleotemperature reconstruction của Alley (2000), gồm 1.586 điểm không đều từ khoảng 50 ka BP đến gần hiện tại theo bài.                                   | Nhiệt độ tái dựng (°C) theo tuổi lịch BP. So với bước ấm lên cuối Younger Dryas. Phương trình động lực, control parameter và attractor là *Not reported*. NOAA mô tả chuỗi là tái dựng đã làm trơn từ phân tích stable isotope.                                                               | §3 [23], Fig. 3a. [NOAA/NCEI](https://www.ncei.noaa.gov/access/paleo-search/study/2475) |

### 5.3. Model Assumptions

- **Paper-reported.** Tuyến tính hóa cục bộ chuỗi đơn biến bằng AR(1) với Gaussian white noise. Baseline chọn $1/\kappa_i\ll\Delta t\ll 1/\kappa$, trong đó $\kappa_i$ là decay rate của mode nhanh và $\kappa$ của mode chậm. §2.1 nêu $\Delta t=50$ và đề xuất cửa sổ ACF khoảng 10% độ dài chuỗi. (§2.1 [8]–[11].)
- **AI-generated interpretation.** Để đọc $\zeta$ như proxy cho decay rate, observable cần chứa tín hiệu của mode chậm. Trong mỗi cửa sổ, drift của trạng thái nền và sự thay đổi thống kê của nhiễu cần đủ nhỏ để phép so sánh với AR(1) có nghĩa. Calibration vẫn phụ thuộc vào mô hình cục bộ. (§§2.3–2.4, §4 [25].)

### 5.4. Model Construction and Modification

| Component                 | Original structure                                                                                                                 | Modification                                                                                                                                      | Scientific purpose                                                                                                    | Source            |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ----------------- |
| Degenerate fingerprinting | AR(1) cục bộ. Khử linear trend trong cửa sổ trượt, cộng các block không chồng lấn, dùng ACF để ước lượng $c$. | Dùng DFA1 ở dải thang ngắn thay cho bước aggregation và ước lượng ACF.                                                                 | Giảm ảnh hưởng của biến động rất ngắn và giữ số điểm trong chuỗi có độ dài hạn chế.             | §§2.1–2.3      |
| Thang của chỉ báo      | $c$ theo tham số AR(1) và ACF.                                                                                                 | Dùng $\alpha$ trực tiếp hoặc chuyển sang $\zeta$ qua fit thực nghiệm.                                                                  | Đưa hai chỉ báo về thang gần tương đương trong benchmark AR(1).                                            | §2.4, Fig. 1c–d |
| GENIE-1                   | C-GOLDSTEIN và bộ tham số có sẵn.                                                                                             | Áp ramp CO$_2$ và thêm stochastic freshwater flux perturbation ở các biên độ khác nhau. Sửa governing equations là *Not reported*. | Tạo collapse dưới forcing và bổ sung biến thiên vì mô hình khí quyển đơn giản tự tạo ít dao động. | §3 [22], Fig. 2  |

### 5.5. Research and Experimental Design

| Scenario | Thiết lập và đối chiếu                                                                                                                                                                                                                                                                                                          | Điểm còn thiếu                                                                                                                                                                              |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AR(1)    | $0\le c<1$, bước 0.001 theo Fig. 1c. Chuỗi chính dài 20.000 điểm, 20 realization/mỗi $c$. §2.4 báo $y_0$ lấy từ Gaussian có trung bình 0 và độ lệch chuẩn $1/\sqrt{1-c^2}$, ứng với phân phối dừng khi innovation có phương sai 1. §2.5 đối chiếu ACF–DFA trên chuỗi 20.000 và 200 điểm. | Seed, lưới $s$ trong dải fit, cấu hình ACF của từng benchmark và tính độc lập giữa ensemble hiệu chuẩn với ensemble kiểm tra là *Not reported*.                           |
| GENIE-1  | CO$_2$ tăng từ 278 ppm tiền công nghiệp với tốc độ 0.003% mỗi năm mô hình, đến khoảng 1.250 ppm sau 50.000 năm. Năm run khác biên độ nhiễu freshwater flux. DFA1 dùng cửa sổ 5.000 điểm hằng năm, gán kết quả vào cuối cửa sổ. (§3 [22], Fig. 2.)                                             | Trạng thái đầu đầy đủ, biên độ và cấu trúc thời gian của nhiễu, bước trượt, run đối chứng không collapse và cách tổng hợp error bars Fig. 2b là *Not reported*. |
| GISP2    | 1.586 điểm lấy mẫu không đều. DFA1 dùng cửa sổ 500 điểm, gán vào giữa cửa sổ. Theo bài, baseline ACF kèm aggregation thiếu dữ liệu khả dụng trong thiết lập này. (§3 [23], Fig. 3.)                                                                                                                       | Cách xử lý khoảng cách thời gian không đều trong fit DFA, quy tắc gán mốc giữa trên trục lịch, bước trượt và độ nhạy theo cửa sổ là *Not reported*.                |

### 5.6. Transition Definition and Criteria

- **Tham chiếu lý thuyết.** $c=1$ tại biên unit root của AR(1). $\alpha\approx1.5$ là mốc random walk dùng làm tham chiếu gần tới hạn. (§2.3 [16]–[18].)
- **Dấu hiệu operational.** Tác giả xét xu hướng $c$ hoặc $\zeta$ tiến gần 1 và nêu kink ở GENIE-1 như dấu hiệu bổ sung có thể có khi chuỗi đổi dạng. Quy tắc báo động định trước, độ dốc tối thiểu, số cửa sổ vượt ngưỡng và ngưỡng có hiệu chuẩn xác suất là *Not reported*. (§2.1 [9], §2.3 [18], §3 [22].)
- **Mốc GENIE-1.** Đường chấm đứng tại ~38.000 năm đánh dấu chỗ chuỗi $q$ đổi mẫu hình trong vùng collapse. Giá trị CO$_2$ tới hạn từ equilibrium continuation, điểm bifurcation tất định và tiêu chí số xác định lúc collapse là *Not reported*. (§3 [22], Fig. 2.)
- **Mốc GISP2.** Bước ấm lên từ khoảng $-45$ đến $-30\,^\circ\mathrm{C}$ cuối Younger Dryas, khoảng 12 ka BP theo bài. Mốc dựa trên sự kiện quan sát trong chuỗi tái dựng. (§3 [23], Fig. 3.)

### 5.7. Mechanism Investigation

Chỉ báo dựa vào quan hệ giữa unit root và hồi phục chậm trong mô hình giảm chiều. GENIE-1 phục vụ kịch bản collapse dưới ramp CO$_2$ có nhiễu. Theo taxonomy B/N/R, **AI-derived interpretation** xem B-tipping là một giả thuyết phù hợp với cách đặt bài toán GENIE-1. Bài cung cấp trajectory collapse và EWS. Để phân loại B-, N-, R-tipping hoặc tương tác sẽ cần thêm equilibrium continuation, đối chứng theo tốc độ ramp và đối chứng tất định hoặc theo biên độ nhiễu. GISP2 cho thấy rapid warming, với cơ chế bifurcation được tác giả để mở. (§§2.1–2.3, §3 [22]–[23], §4.)

### 5.8. Mathematical and Computational Methods

| Method                              | Scientific purpose                                                           | Implementation logic                                                                                                                             | Assumptions                                                                                                               | Source                                            |
| ----------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| ACF-propagator                      | Đo persistence ở bước lấy mẫu đã gộp và liên hệ tới $\kappa$. | Bỏ linear trend, cộng các block dài $\Delta t$, tính ACF và ước lượng decay theo AR(1) trong mỗi cửa sổ. §2.3 nhấn mạnh lag-1. | Mode chậm chi phối sau aggregation và số block đủ để ước lượng.                                               | §2.1 [8]–[11], §2.3 [17]                       |
| DFA1                                | Đo persistence theo nhiều thang ngắn bằng $\alpha$.                    | Tạo profile, fit tuyến tính trong các đoạn ở mỗi $s$, lấy $F(s)$ rồi hồi quy log–log.                                            | Một slope có ý nghĩa trong dải thang đã chọn. Khả năng detrending phụ thuộc bậc DFA.                         | §2.2 [14]–[15], §2.3 [16]–[18], Eqs. (1)–(2) |
| Hiệu chuẩn đa thức từng đoạn | Đưa $\alpha$ về thang $c$ để so sánh hai estimator.                | Fit hàm thuận trên AR(1), rồi suy ngược $\zeta$ từ $\widehat\alpha$.                                                                  | Dải tính DFA và động lực cục bộ đủ gần thiết lập đã hiệu chuẩn. Quy tắc chọn nhánh là *To verify*. | §2.4 [19]–[20], Fig. 1c–d                      |

Hàm hiệu chuẩn công bố trong §2.4 [20], với ký hiệu $g$ đặt ở đây để chỉ hàm thuận.

$$
\alpha=g(c)=
\begin{cases}
0.91c^3-0.37c^2+0.49c+0.52,&0<c\le0.936,\\
-12.38c^2+25.14c-11.28,&0.936<c\le0.967,\\
0.72c+0.75,&0.967<c<1.
\end{cases}
$$

Tác giả đề xuất $\zeta$ có thể vượt 1 với các chuỗi có persistence rất cao, chẳng hạn $\alpha>1.5$. Hàm in có miền $0<c<1$. §08 của hồ sơ phân tích các điểm cần xác minh khi đảo hoặc ngoại suy fit. (§2.4 [20], PDF trang 3.)

### 5.9. Data Analysis, Detection and Prediction

**GENIE-1** là phân tích hồi cứu với cách gán thời gian tương tự monitoring. Mỗi $\zeta(t)$ theo Fig. 2b dùng dữ liệu có sẵn đến cuối cửa sổ $t$. Khoảng xu hướng 35.000–40.000 năm bao gồm cả trước và sau mốc ~38.000 năm. Lead time theo ngưỡng đã định trước và performance từng run là *Not reported*. (§3 [22], Fig. 2, §4 [24].)

**GISP2** là phân tích hồi cứu với cửa sổ đặt giữa. Mỗi giá trị gán cho một thời điểm dùng cả mẫu muộn hơn mốc đó. Kết quả xác định được vùng chỉ báo tăng quanh chuyển dịch trong dữ liệu cổ nhiệt. Lead time prospective từ Fig. 3 là *Not applicable*. (§3 [23], Fig. 3 caption.)

Baseline ACF được đối chiếu trực tiếp trên AR(1). So sánh accuracy theo metric tổng hợp, formal training/test split, forecast horizon, tỷ lệ false positives và false negatives là *Not reported*. D-O events trên phần cổ của GISP2 là ví dụ bài cho biết đã bỏ sót ở độ phân giải hiện có. (§2.5 [21], §3 [23], §4.)

### 5.10. Validation Strategy

| Tầng kiểm tra         | Chuẩn và mục tiêu                                                       | Phạm vi bằng chứng                                                                                                  |
| ----------------------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Giải tích             | $c=e^{-\kappa\Delta t}$, ACF của AR(1) và random walk ở biên $c=1$. | Cơ sở diễn giải hồi phục cục bộ. Fit $\alpha(c)$ dựa vào mô phỏng. (§§2.1–2.4.)                       |
| Numerical benchmark     | $c$ sinh AR(1) và ACF-propagator làm tham chiếu cho $\zeta$.         | Tương hợp giữa estimator trong họ đã hiệu chuẩn. (§§2.4–2.5, Fig. 1.)                                      |
| Mô phỏng khí hậu    | Mốc đổi dạng của overturning và năm run khác biên độ nhiễu.     | Minh họa chỉ báo theo thời gian trên model trajectories có collapse. (§3 [22], Fig. 2.)                         |
| Quan sát cổ khí hậu | Bước ấm lên cuối Younger Dryas trong GISP2.                            | Phân tích nguyên gốc trên dữ liệu sẵn có, căn chỉnh hồi cứu theo cửa sổ gán giữa. (§3 [23], Fig. 3.) |

### 5.11. Reproducibility

- **Code và triển khai.** Repo, phần mềm, seeds, lưới $s$, xử lý phần đoạn DFA còn dư, đảo fit tại ranh giới, bước trượt và định nghĩa error bars Fig. 2b là *Not reported* trong PDF. §2.5 nêu error bars của DFA ở Fig. 1d giữ thang $\alpha$ trước phép đổi sang $\zeta$.
- **Dữ liệu.** NOAA/NCEI lưu GISP2 temperature reconstruction của Alley (2000), với khoảng 49.981–95 cal yr BP. *To verify* tập con hoặc bản tệp cụ thể tạo đúng 1.586 điểm trong Fig. 3. Trường URL dữ liệu trỏ tới GISP2. URL đầu ra năm run GENIE-1 là *Not reported* trong §3. [NOAA/NCEI GISP2](https://www.ncei.noaa.gov/access/paleo-search/study/2475)
- **Reproduction status.** Đã đối chiếu công thức, hình và thiết lập trong nguồn. Chưa chạy tái lập Fig. 1–3. Cấu hình AR(1) đủ để xây dựng benchmark độc lập với các quy tắc triển khai còn thiếu được ghi rõ. (§§2.1–2.5.)

## 06. Results and Scientific Evidence

### Main Results

1. **Hiệu chuẩn AR(1).** Khi $c$ tăng, ACF phẳng hơn ở thang ngắn và $\alpha$ tăng về gần 1.5. Với 20.000 điểm, $\zeta$ theo sát ACF-propagator trên dải đã khảo sát. Với 200 điểm, theo §2.5, ACF lệch nhiều hơn ở vùng $c$ thấp và có error bars nhỏ hơn gần $c=1$. Kết quả 200 điểm được báo trong văn bản. (§2.5 [21], Fig. 1.)
2. **Collapse GENIE-1.** $\zeta$ tiến tới mốc gần 1 trong giai đoạn khoảng 35.000–40.000 năm. Fig. 2b cho thấy kink giảm gần ~38.000 năm rồi tăng tiếp. Tác giả liên hệ kink với thay đổi đột ngột của mẫu hình và mất memory trong chuỗi. Đây là diễn giải từ đầu ra mô phỏng. (§3 [22], Fig. 2.)
3. **Younger Dryas.** $\zeta$ tăng dài hạn và đạt quanh 1 ở vùng kết thúc Younger Dryas. Fig. 3b cũng cho thấy các đỉnh và dao động quanh vùng đó. D-O events ở phần sớm của chuỗi có độ phân giải quá thấp để phương pháp nhận diện theo báo cáo. (§3 [23], Fig. 3.)

### Original Figure and Table Analysis

| Hình                   | Trục, điều kiện và quan sát đối chiếu từ PDF                                                                                                                                                                                                                                                                     | Kết luận được hỗ trợ                                                                                                                                  |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Fig. 1a–b, PDF trang 2 | (a) $C(s)$ theo lag $s$ trên trục log–log, $c=0.99$ suy giảm chậm hơn $c=0.9$. (b) $F(s)$ theo $s$ khoảng 10–100 trên trục log–log, với các đường hướng dẫn slope 0.5 và 1.5.                                                                                                              | Hồi phục dài hơn làm tăng persistence ngắn hạn trong AR(1). Xấp xỉ exponential bằng power-law được dùng trong dải thang ngắn.               |
| Fig. 1c–d, PDF trang 2 | Trục ngang là $c$ sinh AR(1). (c) $\widehat\alpha$ tăng theo $c$. (d) $c$ ước lượng (xám) và $\zeta$ (đen) gần chồng lên nhau. Caption nêu 20 chuỗi 20.000 điểm/mỗi $c$. §2.5 ghi error bars của DFA trong (d) giữ thang $\alpha$.                                                      | Hai ước lượng điểm tương hợp sau hiệu chuẩn. So sánh uncertainty cần đưa error bars về cùng một thang.                                     |
| Fig. 2a–b, PDF trang 4 | Trục ngang là năm mô hình. (a) $q$ (Sv) của năm run giảm về gần 0 trong collapse. (b) $\zeta$ và error bars từ cửa sổ 5.000 điểm gán ở cuối. Đường chấm đứng đánh dấu chỗ đổi dạng gần ~38.000 năm. Theo caption, đường liền đứng ở (a) biểu thị ranh giới cửa sổ cuối. | Chỉ báo tăng và đổi dạng quanh collapse. Caption nêu dùng DFA1 với detrending tối thiểu để giữ trend có thể liên quan đến chuyển dịch. |
| Fig. 3a–b, PDF trang 4 | Trục ngang ghi years BP, từ khoảng $-50.000$ đến 0. (a) $T$ (°C) tái dựng, mật độ điểm thay đổi. (b) $\zeta$ từ cửa sổ 500 điểm gán giữa, đạt vùng 1 quanh bước ấm lên.                                                                                                                 | Persistence thay đổi quanh rapid warming trên một chuỗi lấy mẫu không đều. Căn chỉnh hình hỗ trợ nhận diện hồi cứu.                       |

### Quantitative Results

| Result                                                | Value                                                               | Unit                                           | Conditions                                                      | Source              |
| ----------------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------------------- | --------------------------------------------------------------- | ------------------- |
| Dải fit thang ngắn                                  | Khoảng 10–100                                                     | Đơn vị thời gian benchmark                 | Slope $\log F(s)$ theo $\log s$ trên AR(1)                 | §2.3 [16], Fig. 1b |
| Grid hiệu chuẩn và số realization                 | $0\le c<1$, bước 0.001, 20 chuỗi dài 20.000 điểm/mỗi $c$ | $c$ không thứ nguyên, điểm/chuỗi       | Mô phỏng tại mỗi $c$ cố định                           | §2.4, Fig. 1c–d   |
| Mốc scaling và propagator                           | $\alpha\approx1.5$, $c\approx1$                                 | Không thứ nguyên                            | Giới hạn gần random walk của benchmark                      | §2.3 [16]–[18]    |
| Cửa sổ GENIE-1 và mốc collapse                    | 5.000, khoảng 38.000                                               | Điểm hằng năm/cửa sổ, năm mô hình     | Năm run có stochastic freshwater flux và cửa sổ gán cuối | §3 [22], Fig. 2    |
| Giai đoạn $\zeta$ tiến gần tới hạn ở GENIE-1 | Khoảng 35.000–40.000                                              | Năm mô hình                                 | Khoảng mô tả quanh collapse                                  | §3 [22], Fig. 2b   |
| GISP2 và cửa sổ                                    | 1.586, 500                                                          | Điểm toàn chuỗi, điểm/cửa sổ           | Lấy mẫu không đều và cửa sổ gán giữa                  | §3 [23], Fig. 3    |
| Warming GISP2 và mốc gần tới hạn                 | Khoảng $-45$ đến $-30$, $\zeta\approx1$ quanh 12 ka BP     | °C, không thứ nguyên, nghìn năm lịch BP | Cuối Younger Dryas theo mốc xấp xỉ trong bài               | §3 [23], Fig. 3    |

### Claim–Evidence Mapping

| Scientific claim                                                             | Supporting evidence                                      | Evidence type                                  | Evidence origin                                                   | Source location                        |
| ---------------------------------------------------------------------------- | -------------------------------------------------------- | ---------------------------------------------- | ----------------------------------------------------------------- | -------------------------------------- |
| $c$ tăng về 1 khi hồi phục chậm dần trong mô hình cục bộ.        | $c=e^{-\kappa\Delta t}$ và ACF của AR(1)             | Analytical result dưới giả định đã nêu | Secondary framework dùng trong phương pháp gốc và bản sửa | §2.1 [8]–[10], Held & Kleinen (2004) |
| DFA hiệu chuẩn cho propagator gần với ACF trên AR(1) dài.              | Ensemble theo lưới $c$, hai estimator gần nhau      | Numerical simulation, computational validation | Original                                                          | §§2.4–2.5, Fig. 1c–d               |
| DFA-propagator tăng và có kink quanh collapse mô phỏng.                 | $\zeta$ gán cuối cửa sổ và mốc đổi dạng $q$ | Numerical simulation                           | Original                                                          | §3 [22], Fig. 2                       |
| Có dấu hiệu tăng persistence quanh cuối Younger Dryas.                  | DFA1 trên nhiệt độ tái dựng, cửa sổ gán giữa   | Observational evidence, phân tích hồi cứu  | Original analysis trên secondary dataset                         | §3 [23], Fig. 3                       |
| Xu hướng propagator có thể cảnh báo bifurcation khí hậu tương lai. | Động cơ giải tích và hai minh họa hồi cứu       | Hypothesis về khả năng dự báo             | Original author proposal                                          | §4 [24]–[25]                         |

### Scope of Mechanism Verification

Tính chất AR(1) giải thích quan hệ decay rate–persistence dưới giả định ổn định cục bộ. Bài kiểm tra estimator bằng mô phỏng và minh họa EWS trong GENIE-1. GISP2 cho thấy một chuyển dịch nhiệt độ quan sát được. Bằng chứng để phân loại cơ chế gồm equilibrium branches, đáp ứng khi đổi tốc độ forcing và xác suất thoát basin dưới nhiễu nằm ngoài thiết kế của bài. Các cơ chế thay thế cụ thể cho $\alpha$ tăng gồm thay đổi phổ nhiễu, drift và bước nhảy lọt vào cửa sổ. (Các cơ chế thay thế là **AI-generated interpretation** từ §§2–4.)

## 07. Discussion and Authors' Limitations

- Cửa sổ dài cho ước lượng ổn định hơn và tăng bất định khi gán thay đổi cho một thời điểm cụ thể. Tác giả xem xu hướng sớm là dấu hiệu giả thuyết vì feedback hoặc thay đổi forcing có thể ngăn chuyển dịch. (§4 [24].)
- Cả hai phiên bản dựa vào tuyến tính hóa nên có thể thất bại khi nonlinearities phức tạp. Chuỗi thật có thể cần kiểm tra và hiệu chuẩn lại. (§§2.4–2.5, §4 [25].)
- Tác giả đề xuất chuỗi khí hậu dài hơn thang thời gian chuyển dịch khoảng một bậc độ lớn và độ phân giải thời gian mịn hơn khoảng một bậc độ lớn. Tại thời điểm viết, họ chưa tìm được chuỗi chẩn đoán Atlantic overturning đáp ứng cả hai điều kiện. Đây là yêu cầu thực hành họ đề xuất. (§4 [25].)
- Trong GISP2, lấy mẫu không đều và ít điểm hạn chế phép đo. Tác giả để mở câu hỏi liệu bước ấm lên có ứng với bifurcation trong phase diagram hay không. Độ phân giải của dữ liệu hạn chế khả năng phát hiện các Dansgaard–Oeschger (D-O) events. (§3 [23].)

## 08. Critical Evaluation

Các nhận định sau là **AI-generated interpretation**.

1. **Benchmark có ground truth cho estimator.** Lưới $c$ biết trước và so sánh theo độ dài giúp đánh giá hai phương pháp. Do $\zeta$ được dựng để khớp thang $c$ trên cùng họ AR(1), sự tương hợp chủ yếu đánh giá calibration trong họ này. Accuracy trên chuỗi khí hậu cần kiểm tra riêng. Error bars của DFA ở Fig. 1d còn giữ thang $\alpha$ theo §2.5. (Figs. 1c–d, §§2.4–2.5.)
2. **Phép đảo $\alpha\mapsto\zeta$ có quy tắc cần xác minh.** Thay $c=0.936$ vào hai nhánh kề nhau cho $\alpha$ khoảng 1.40071 và 1.40497. Tại $c=0.967$, nhánh giữa cho 1.45398 và giới hạn nhánh trên cho 1.44624. Hệ số in dẫn đến khoảng trống gần điểm nối đầu và chồng lấn gần điểm nối sau. Ở biên $c\to1^-$, fit tuyến tính tiến tới $\alpha=1.47$, trong khi 1.5 là mốc random walk xấp xỉ. Ngoại suy nghịch đảo tuyến tính với $\alpha=1.5$ sẽ cho $\zeta\approx1.042$. Cần xác minh cách xử lý nhánh, làm tròn, ngoại suy và uncertainty trước khi dùng $\zeta=1$ làm ngưỡng số. Các giá trị này đến từ phép thế vào fit công bố. (§2.4 [20], PDF trang 3.)
3. **Persistence có nhiều nguồn.** Drift còn lại sau DFA1, đổi biên độ hoặc phổ nhiễu, chu kỳ và bước nhảy đều có thể ảnh hưởng slope. DFA1 loại đường tuyến tính trong profile, vì vậy linear trend của chuỗi gốc có thể vẫn đóng góp. Caption Fig. 2 nói tác giả muốn giữ trend có thể mang thông tin chuyển dịch. Chuỗi đối chứng giữ độ ổn định cố định nhưng có drift hoặc đổi phổ sẽ giúp đánh giá specificity. (§2.2 [15], §2.4 [19], Fig. 2 caption.)
4. **Cách gán thời gian giới hạn suy luận về lead time.** Kink ở GENIE-1 có thể xuất hiện do chính bước đổi mẫu hình đi vào cửa sổ. Biến đổi quan sát trong GISP2 có thể góp vào các điểm $\zeta$ được đặt sớm hơn nó do cửa sổ gán giữa. Để kiểm tra dự báo cần đặt quy tắc phát cảnh báo trước, chỉ dùng dữ liệu sẵn có, rồi đánh giá trên run có và không có chuyển dịch. (§3, Figs. 2–3, §4 [24].)
5. **Thang theo số mẫu và thang thời gian vật lý.** Trong GISP2, cùng 500 điểm có thể bao phủ các khoảng năm khác nhau. Dải $s$ điểm cũng có thể tương ứng các khoảng vật lý khác nhau giữa các đoạn. Thay đổi mật độ quan sát vì vậy có thể làm giảm khả năng so sánh $\alpha$ dọc chuỗi. Cần đối chiếu cách xử lý thời gian thật và độ nhạy với resampling. (§3 [23], Fig. 3.)

## 09. Scientific and Methodological Insights

- Cơ sở động lực của chỉ báo đi từ $\kappa$ giảm đến persistence tăng, rồi đến estimator quan sát persistence. Benchmark AR(1) kiểm tra cách estimator phản ánh một decay rate đã biết. Bifurcation của hệ gốc cần kiểm tra ở cấp mô hình hoặc qua perturbation. (§§2.1–2.5.)
- Có thể tái sử dụng cách giữ song song slope thô $\alpha$ và thang $\zeta$ đã hiệu chuẩn. $\alpha$ cho thấy tác động của dải thang và detrending. $\zeta$ tạo thang so sánh với ACF, kèm bất định phát sinh từ phép đảo. (**AI-generated interpretation** từ §2.4, Fig. 1.)
- Trước khi so sánh estimator, xác định mục tiêu là đo hồi phục cục bộ, phát hiện đổi dạng hay cảnh báo tiến cứu. Sampling, dải thang fit, kích thước cửa sổ và timestamp quyết định khả năng trả lời từng câu hỏi. (**AI-generated interpretation** từ Figs. 2–3 và §4.)

## 10. Relevance to My Research

**AI-generated interpretation cho Nonlinear Time Series Analysis of Biomedical Signals.** DFA1 ở thang ngắn là feature ứng viên cho chuỗi RR hoặc đặc trưng EEG theo thời gian. Calibration AR(1) của bài có thể dùng để bắt đầu kiểm tra estimator. Với tín hiệu sinh lý, quan hệ giữa observable và mode hồi phục cần được đặt trong mô hình quan sát có tính đến hoạt động, artifacts, nhịp sinh lý và mật độ lấy mẫu. §1 [6] dẫn ứng dụng DFA cho heartbeat fluctuations như tài liệu nền.

Một câu hỏi luận án khả thi là **DFA1 trên cửa sổ chỉ dùng dữ liệu quá khứ có cung cấp thông tin về recovery rate hoặc lead time ngoài lag-1 ACF trong mô hình sinh lý có ground truth và trên chuỗi thực có mốc chuyển trạng thái độc lập?** Có thể bắt đầu từ normal form có decay rate biết trước và các đối chứng đẳng ổn định có colored noise hoặc drift. Ở dữ liệu thực, cần mốc chuyển trạng thái được gán độc lập với chỉ báo, nhiều đoạn không chuyển và dải thang vật lý đủ quan sát. Khi có nhiều người, giữ bản ghi của mỗi người trong cùng tập khi hiệu chuẩn và kiểm định. Đánh giá lead time, tần suất cảnh báo sai theo thời gian quan sát và độ nhạy theo cửa sổ, sampling, dải thang. Diễn giải cơ chế cần đối chiếu với biến trạng thái, perturbation response hoặc bifurcation structure của mô hình.

## 11. Literature Connections

- H. Held và T. Kleinen (2004), **Detection of climate system bifurcations by degenerate fingerprinting**. Nguồn của phép giảm chiều, mode chậm và aggregation. Ref. trong §2.1. Đã đối chiếu metadata và phần phương pháp liên quan. [AGU/Wiley](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2004GL020972)
- J. W. Kantelhardt, E. Koscielny-Bunde, H. H. A. Rego, S. Havlin và A. Bunde (2001), **Detecting long-range correlations with detrended fluctuation analysis**. Nền cho detrending order, finite-size effects và crossover. Ref. trong §2.2. Đã đối chiếu metadata và abstract. [Bar-Ilan University](https://cris.biu.ac.il/en/publications/detecting-long-range-correlations-with-detrended-fluctuation-anal/)
- T. M. Lenton et al. (2006), **Millennial timescale carbon cycle and climate change in an efficient Earth system model**. Nguồn mô hình và bộ tham số *traceable* trong §3 [22]. Đã đối chiếu metadata và abstract. [University of Bristol](https://research-information.bris.ac.uk/en/publications/millennial-timescale-carbon-cycle-and-climate-change-in-an-effici/)
- R. B. Alley (2000), **The Younger Dryas cold interval as viewed from central Greenland**. Nguồn GISP2 và chronology của chuyển dịch ở Fig. 3. Đã đối chiếu thư mục và provenance dữ liệu qua NOAA. [NOAA/NCEI](https://www.ncei.noaa.gov/access/paleo-search/study/2475)
- T. M. Lenton, V. N. Livina, V. Dakos, E. H. van Nes và M. Scheffer (2012), **Early warning of climate tipping points from critical slowing down: comparing methods to improve robustness**. Bài nối tiếp để kiểm tra độ nhạy theo aggregation, detrending và cửa sổ. Đã đối chiếu abstract và phần mở đầu. [The Royal Society](https://royalsocietypublishing.org/doi/10.1098/rsta.2011.0304)

## 12. Future Investigation

**Tác giả đề xuất.** So sánh lại hai propagator và hiệu chuẩn lại DFA khi động lực thật khác chuẩn AR(1). Áp dụng trên chuỗi mô hình khí hậu và kiểm tra triển vọng dự báo khi có dữ liệu quan sát đủ dài và mịn. (§2.5 [21], §4 [25].)

**AI-generated suggestions.**

1. Tái lập Fig. 1 trước. Báo sai lệch và độ phân tán của $\widehat c$ và $\zeta$ theo $c$ biết trước ở $N=200$ và $20.000$. Dùng ensemble riêng để hiệu chuẩn và đánh giá. Kiểm tra dải thang, nhánh nghịch đảo và cách truyền uncertainty sang $\zeta$.
2. Trên mô hình có bifurcation xác định được, thay mức và tốc độ forcing, thêm các kịch bản có hoặc không có nhiễu. Dùng ngưỡng lý thuyết và thời điểm trajectory rời trạng thái làm hai mốc riêng. Thêm chuỗi ổn định có trend, colored noise hoặc bước nhảy ngoại sinh để kiểm tra specificity.
3. Xác minh tệp GISP2 và tái lập cửa sổ 500 điểm. Đối chiếu kết quả gán giữa với cửa sổ gán cuối, cửa sổ có cùng độ dài vật lý và độ nhạy theo dải thang. Đánh giá riêng khả năng định vị Younger Dryas và khả năng nhận diện D-O events.

## 13. Systematic Data Extraction

| Extraction field                | Extracted information                                                                                                                                                        | Source location                                                                      |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Article type                    | Original research, methodological, computational, observational application                                                                                                  | §§2–3                                                                             |
| Study design                    | Hiệu chuẩn và so sánh trên AR(1), phân tích hồi cứu GENIE-1 và GISP2                                                                                               | §§2.4–2.5, §3                                                                    |
| Research problem                | Ước lượng hồi phục chậm trong chuỗi khi ACF kèm aggregation bị hạn chế bởi trend, nhiễu và độ dài                                                          | §§1, 2.1–2.3                                                                      |
| Research objectives             | Xây dựng DFA-propagator, so với ACF và kiểm tra tín hiệu quanh chuyển dịch khí hậu                                                                                | §1 [7], §§2–3                                                                    |
| Application domain              | Atlantic overturning và Greenland paleoclimate                                                                                                                              | §3, Figs. 2–3                                                                      |
| Investigated phenomenon         | Critical slowing down, persistence thang ngắn và chuyển dịch khí hậu nhanh                                                                                             | §§2–3                                                                             |
| Tipping mechanism               | Unspecified. **AI-derived interpretation** xem B-tipping là giả thuyết cho collapse dưới ramp trong GENIE-1. GISP2 ghi rapid warming.                             | §3 [22]–[23], §05.7 hồ sơ                                                       |
| Mechanism identification status | AR(1) minh họa decay rate giảm. GENIE-1 cho collapse mô phỏng. GISP2 cho bước nhiệt độ hồi cứu. Xác nhận cơ chế của hai chuyển dịch là *Not reported*.  | §§2–3                                                                             |
| Theoretical framework           | Degenerate fingerprinting, local linearization, AR(1), DFA scaling                                                                                                           | §§2.1–2.4, Eqs. (1)–(2)                                                          |
| Dynamical model                 | AR(1) và GENIE-1/C-GOLDSTEIN. GISP2 là chuỗi tái dựng.                                                                                                                  | §2.1, §3                                                                           |
| Model origin                    | Held & Kleinen (2004) cho phương pháp. Edwards & Shepherd (2002), Edwards & Marsh (2005), Lenton et al. (2006) cho mô hình khí hậu.                                   | §§2.1, 3 [22], References                                                          |
| Model modifications             | Đổi estimator ACF sang DFA1 có calibration. GENIE-1 có CO$_2$ ramp và freshwater flux perturbation.                                                                   | §§2.3–2.4, §3 [22]                                                               |
| State variables                 | $y_n$ trong AR(1). GENIE-1 ghép đại dương, khí quyển và băng biển, state vector chi tiết *Not reported*.                                                      | §2.1 [8], §3 [22]                                                                  |
| Observable variables            | $y_n$, cực đại Atlantic overturning stream function hằng năm $q$ (Sv), nhiệt độ GISP2 (°C)                                                                      | §2.1, Fig. 2a, Fig. 3a                                                              |
| Attractor type                  | Fixed point hút của drift AR(1) với $0\le c<1$. Loại attractor đầy đủ của GENIE-1 và GISP2 là *Not reported*.                                                 | §2.1, §3                                                                           |
| Control parameters              | $c$ trên lưới AR(1). CO$_2$ là driver trong GENIE-1. Control parameter GISP2 là *Not reported*.                                                                   | Fig. 1c, §3 [22]–[23]                                                              |
| External forcing                | Ramp CO$_2$ 0.003% mỗi năm mô hình từ 278 ppm trong GENIE-1                                                                                                           | §3 [22]                                                                             |
| Stochastic noise                | Gaussian white innovations với scale $\sigma$ trong AR(1). GENIE-1 có freshwater perturbation khác biên độ giữa năm run. Biên độ cụ thể là *Not reported*. | §2.1 [8], §3 [22], Fig. 2a                                                         |
| Transition definition           | Biên unit root trong benchmark, collapse $q$ trong GENIE-1, warming cuối Younger Dryas trong GISP2                                                                       | §2.3 [16]–[18], §3                                                                |
| Transition criterion            | Mốc $c\to1$, $\alpha\approx1.5$, $\zeta$ tiến gần 1. Mốc đổi dạng $q$ ~38.000 năm và warming ~12 ka BP. Quy tắc alarm định trước là *Not reported*. | §§2.3–2.4, Figs. 2–3                                                             |
| Analysis methodology            | Profile tích lũy, detrending DFA1, slope log–log, hiệu chuẩn đa thức từng đoạn, cửa sổ trượt                                                                   | §§2.2–2.5, §3                                                                    |
| EWS / Predictors                | $\widehat{\alpha}$ và $\zeta$ theo thời gian, với ACF-propagator $c$ làm baseline                                                                                  | §§2.1–2.5, Figs. 2–3                                                             |
| Validation strategy             | Đối chiếu $c$ sinh AR(1) và ACF, đối chiếu chỉ báo với hai mốc chuyển trạng thái đã biết                                                                  | §2.5, §3                                                                           |
| Evidence type                   | Giải tích trong mô hình cục bộ, numerical simulation, computational validation, phân tích quan sát hồi cứu                                                        | §§2–3, Figs. 1–3                                                                 |
| Evidence origin                 | Original AR(1) benchmark, model runs và phân tích GISP2. Framework ACF/DFA và dữ liệu GISP2 kế thừa.                                                                 | §§2–3, References                                                                 |
| Main scientific findings        | Hai propagator gần nhau sau hiệu chuẩn trên AR(1) dài. $\zeta$ tăng quanh collapse GENIE-1 và warming GISP2.                                                        | §2.5, §3, Figs. 1d–3                                                              |
| Main quantitative results       | 20 chuỗi × 20.000 điểm mỗi $c$. GENIE-1 cửa sổ 5.000, collapse ~38.000 năm. GISP2 1.586 điểm, cửa sổ 500, warming ~12 ka BP.                                   | Fig. 1c–d, §3 [22]–[23], Figs. 2–3                                               |
| Authors' limitations            | Trade-off độ dài cửa sổ và định thời, tuyến tính hóa, yêu cầu độ phân giải và độ dài, GISP2 lấy mẫu không đều                                     | §3 [23], §4 [24]–[25]                                                             |
| Alternative explanations        | Trend, nhiễu màu, mật độ lấy mẫu và bước nhảy trong cửa sổ có thể đổi slope hoặc tạo kink. Đây là **AI-generated interpretation**.               | §§2.2–2.4, Figs. 2–3, §08 hồ sơ                                               |
| Author-identified research gaps | Kiểm tra và hiệu chuẩn lại trên chuỗi thật. Cần chuỗi khí hậu đủ dài và mịn để kiểm tra dự báo.                                                        | §2.5 [21], §4 [25]                                                                 |
| Code availability               | *Not reported*.                                                                                                                                                            | §§2–3, References                                                                 |
| Data availability               | GISP2 công khai tại NOAA/NCEI. Tập con Fig. 3 là *To verify*. Đầu ra năm run GENIE-1 là *Not reported*.                                                          | §3 [22]–[23]. [NOAA/NCEI](https://www.ncei.noaa.gov/access/paleo-search/study/2475) |
| Reproduction status             | Đã kiểm tra nguồn và công thức. Chưa chạy tái lập.                                                                                                                | §05.11 hồ sơ                                                                      |
| Research relevance              | Benchmark cho chỉ báo hồi phục cục bộ và thiết kế đánh giá cảnh báo tiến cứu trên chuỗi sinh lý. Đây là **AI-generated interpretation**.         | §§2–4, §10 hồ sơ                                                               |

## 14. Personal Research Notes

Awaiting personal research notes.

## Revision History

- 2026-12-21 — Tạo hồ sơ từ bản xuất bản, đối chiếu phương trình và Figs. 1–3, xác minh metadata và nguồn GISP2. Ghi ranh giới hiệu chuẩn, cách gán cửa sổ và các chi tiết triển khai còn thiếu để phục vụ tái lập.
