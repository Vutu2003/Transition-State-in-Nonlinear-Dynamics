---
schema_version: "1.0"

paper_id: Boettiger_2012_LimitsToEarlyWarningDetection
title: "Quantifying limits to detection of early warning for critical transitions"
authors:
  - Carl Boettiger
  - Alan Hastings
year: 2012
journal: "Journal of the Royal Society Interface"
volume: "9"
issue: "75"
pages: "2527–2539"
doi: "10.1098/rsif.2012.0125"
url: "https://doi.org/10.1098/rsif.2012.0125"
pdf_path: "paper/5 Quantifying limits to detection of early warning for critical transitions.pdf"

publisher_article_type: "Research article"
article_type: original_research
article_subtypes: [methodological, computational, empirical-reanalysis]
classification_reason: "Đề xuất phương pháp likelihood–bootstrap–ROC, tạo kết quả bằng mô phỏng sinh–tử và thực hiện phân tích mới trên hai chuỗi thực nghiệm hoặc quan sát đã công bố. Đóng góp chính là phương pháp định lượng khả năng phát hiện."
classification_confidence: high

research_group: methodological
research_topics: [critical-transitions, tipping-theory, nonlinear-dynamics, nonlinear-time-series-analysis, mechanistic-modeling, early-warning-signals, detection]
application_domains: [population-ecology, paleoclimatology]
phenomena: [critical-slowing-down, population-collapse, glaciation, false-alarms, missed-detections]
tipping_mechanisms: [B-tipping, N-tipping]
theoretical_concepts: [saddle-node-bifurcation, critical-slowing-down, local-stability, composite-hypotheses, statistical-power]
dynamical_models: [saddle-node-normal-form, linearized-saddle-node-sde, ornstein-uhlenbeck-process, stochastic-birth-death-process]
research_methods: [maximum-likelihood, parametric-bootstrap, roc-analysis, rolling-variance, lag-1-autocorrelation, kendall-tau]

evidence_types: [analytical-result, numerical-simulation, computational-validation, controlled-experiment, observational-evidence, statistical-inference]
evidence_origin: [original, secondary]

reading_status: unknown
reading_depth: unknown
note_status: source-checked
source_review_scope: "Đọc PDF bản xuất bản đủ 13 trang, §§1–6, Figs. 1–8, Tables 1–2 và references. Kiểm tra annotation, metadata và nhãn publisher, README, danh mục dữ liệu, mã ví dụ H6 và phương trình moment LSN trong bản mã công khai. Đối chiếu có chọn lọc với arXiv:1204.6231. PDF không nhúng phụ lục. Chưa chạy tái lập."
human_verified: false

date_first_read: null
date_reviewed: "2026-12-10"
last_updated: "2026-12-10"
discovery_source: null
inclusion_reason: "Cung cấp khung định lượng false alarms và missed detections của EWS trước saddle-node, có thể dùng để thiết kế benchmark cho physiological state transitions."

code_url: "https://github.com/cboettig/earlywarning"
data_url: "https://github.com/cboettig/earlywarning/tree/master/data"
supplementary_materials:
  - "https://github.com/cboettig/earlywarning"
correction_or_erratum: null

tags: [likelihood-ratio, parametric-bootstrap, roc, saddle-node, short-time-series]
---
# Boettiger & Hastings (2012) — Quantifying limits to detection of early warning for critical transitions

## 01. Research Overview

Khi chỉ có một chuỗi quan sát trước chuyển trạng thái, phương sai hoặc tự tương quan tăng có thể xuất hiện cả ở hệ ổn định. Boettiger và Hastings ước lượng mức báo động giả và bỏ sót bằng cách khớp hai stochastic differential equations (SDE), mô phỏng lặp từ từng mô hình, khớp lại cả hai mô hình trên mỗi chuỗi và dựng receiver operating characteristic (ROC). Hai mô hình mô tả trạng thái có lực hồi phục cố định và trạng thái tiến chậm về một saddle-node. Đường ROC cho biết độ phân biệt mà từng chỉ báo đạt được với dữ liệu và giả định cụ thể. (Abstract, §§3–5.)

Đây là **original research** về phương pháp. Original evidence gồm quy trình thống kê, mô phỏng sinh–tử và phân tích mới trên một chuỗi *Daphnia magna* cùng một chuỗi deuterium từ lõi băng. Thí nghiệm *Daphnia* và hồ sơ cổ khí hậu là nguồn dữ liệu có trước. Ở mức false positive rate (FPR) 5%, likelihood đạt true positive rate (TPR) cao hơn rolling variance trong cả ba ví dụ. Ở mức TPR 90%, rolling variance có FPR thấp hơn likelihood trong ví dụ sinh–tử. (Figs. 2–8, Tables 1–2.)

**Nguồn.** Bản PDF được giao là bản xuất bản, online-first ngày 2012-05-16, vào số 9(75) ngày 2012-10-07. Vị trí trong hồ sơ dùng số trang in 2527–2539, tương ứng PDF pp. 1–13. Nhãn publisher là *Research article*. Đã kiểm tra cả hai bảng, tám hình và references. PDF không có phụ lục đính kèm và chưa xác minh được erratum chính thức. Các điểm cần đối chiếu khi tái lập được ghi tại §§04, 05.11 và 06 của hồ sơ. [The Royal Society](https://doi.org/10.1098/rsif.2012.0125) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/22593100/)

## 02. Background and Motivation

Các early-warning signals (EWS) đời đầu tìm dấu hiệu critical slowing down (CSD) như hồi phục chậm, phương sai tăng hoặc tự tương quan tăng. Một quỹ đạo có xu hướng tăng cho thấy chỉ báo có thể phản ứng trước một sự kiện. Để dùng chỉ báo trên một chuỗi mới, còn cần biết xu hướng tương tự xuất hiện thường xuyên đến đâu khi hệ ổn định và bao nhiêu chuỗi tiến về ngưỡng sẽ bị bỏ sót. Các kiểm định Kendall chuẩn giả định độc lập, trong khi dữ liệu gốc có phụ thuộc theo thời gian và các cửa sổ trượt chồng lấn. Xáo trộn thứ tự điểm đo phá vỡ tự tương quan cần giữ trong null model. Cửa sổ ngắn khó ước lượng variance và autocorrelation, còn cửa sổ dài dễ gộp các giai đoạn có động lực khác nhau. (§§1–2, pp. 2527–2529.)

## 03. Research Problem and Contributions

**AI-derived interpretation từ §§2.5, 3.1, 3.5, 3.8 và 5.** Với một đoạn chuỗi, có thể phân biệt hai giả thuyết composite về ổn định cục bộ tốt đến mức nào, với các ngưỡng báo động khác nhau? Liệu deviance từ likelihood có khai thác chuỗi hiệu quả hơn độ dốc theo hạng của rolling variance hoặc autocorrelation?

- Tác giả cụ thể hóa hai giả thuyết bằng OU và linearized saddle-node (LSN), rồi ước lượng tham số từ mỗi chuỗi. (§§3.1–3.4.)
- Tác giả mở rộng so sánh dựa trên bootstrap theo Cox bằng cách ước lượng phân phối của thống kê dưới **cả hai** mô hình. Với hai giả thuyết composite có tham số phải ước lượng, Neyman–Pearson là động cơ so sánh likelihood và bài đánh giá hiệu năng bằng bootstrap. Cùng thiết kế này áp dụng được cho Kendall’s $\tau$ và likelihood. (§§3.4–3.8, 5.)
- Ba ví dụ cho thấy ROC phụ thuộc vào bộ dữ liệu và điểm vận hành. Với cùng một EWS, độ dài quan sát, cường độ tín hiệu và cách lấy mẫu ảnh hưởng đến sai số, dù thiết kế ba ví dụ chưa tách riêng từng yếu tố. (§§3.8, 4.2, 6.)

## 04. Theoretical Foundations

### Saddle-node và critical slowing down

Với $r_t>0$, normal form $\dot x=r_t-(x-\theta)^2$ có hai cân bằng tức thời $x_\pm=\theta\pm\sqrt{r_t}$. Đạo hàm của drift là $-2(x-\theta)$, nên nhánh $x_+$ hút và $x_-$ đẩy. Khi $r_t\downarrow0$, hai nhánh nhập lại tại $x=\theta$. Tốc độ hồi phục cục bộ $\kappa_t=2\sqrt{r_t}$ tiến về 0, dẫn đến hồi phục chậm. Bài dùng forcing tuyến tính $r_t=r_0-mt$, với $m>0$ cho kịch bản tiến về fold. $r_t$ là tham số của mô hình rút gọn, còn $\theta$ dịch vị trí fold trong tọa độ quan sát. (Eqs. (3.1), (3.3), §§2.1, 3.2, pp. 2528–2530. Dấu và độ ổn định được suy trực tiếp từ drift.)

Null $M_0$ là $dX_t=r(\theta-X_t)\,dt+\sigma\,dB_t$, với $r>0$ cố định và $B_t$ là Brownian motion chuẩn. Với OU ở phân phối dừng, $\operatorname{Var}(X_t)=\sigma^2/(2r)$ và $\operatorname{Corr}(X_t,X_{t+\Delta})=e^{-r\Delta}$. Các hệ thức này giải thích kỳ vọng tăng variance và lag-1 correlation khi lực hồi phục yếu dần, trong xấp xỉ gần dừng, với khoảng lấy mẫu và cường độ diffusion thích hợp. LSN có diffusion phụ thuộc thời gian nên xu hướng variance còn phụ thuộc vào tử số. Một fold trong mô hình xác định cũng có thể đi kèm stochastic escape trước ngưỡng. (Eqs. (3.4), (3.8)–(3.11), §§2.1, 3.2. Hai quan hệ OU là hệ quả giải tích.)

### Phương trình LSN và điểm cần đối chiếu

Đặt $\phi(t)=\theta+\sqrt{r_t}$. Bản in Eq. (3.2) viết $dX_t=\sqrt{r_t}(\phi(t)-X_t)\,dt+\sigma\sqrt{\phi(t)}\,dB_t$. Khai triển Eq. (3.1) quanh $x_+$ cho hệ số $2\sqrt{r_t}$. Khi viết transition distribution, đặt $X(t_{i-1})=x_{i-1}$, $\mu(t_{i-1})=x_{i-1}$, $V(t_{i-1})=0$. Dạng tổng quát nhất quán cho linear Gaussian SDE là

$$
\dot\mu=\kappa_t(\phi(t)-\mu),\qquad
\dot V=-2\kappa_t V+\sigma^2\phi(t).
$$

**AI-generated interpretation / To verify, p. 2530 (PDF p. 4).** Eq. (3.10) in hệ số $2\sqrt{r_t}$ trong phương trình trung bình, còn Eq. (3.11) in hệ số $-2\sqrt{r_t}$ trước $V$. Với một SDE vô hướng tuyến tính, hai phương trình in này hàm ý hai giá trị $\kappa_t$ khác nhau. Eq. (3.10) cũng dùng $x_i$ ở vế phải, trong khi phương trình moment cần biến trung bình đang tích phân. Nếu $f$ trong Eq. (3.7) là signed drift như Eq. (3.6), công thức tổng quát cho drift tuyến tính là $2(\partial_x f)V+g^2$. Mã công khai của tác giả trong `R/LSN.R` dùng đúng cặp hệ số như Eqs. (3.10)–(3.11) và tích phân theo giá trị moment hiện tại. Khi tái lập cần ghi rõ đang khớp **triển khai công bố** hay **SDE nhất quán với một giá trị $\kappa_t$**. Hai lựa chọn có thể cho likelihood và ROC khác nhau. [Mã `R/LSN.R` của tác giả](https://rdrr.io/github/cboettig/earlywarning/src/R/LSN.R)

## 05. Research Methodology

### 5.1. Overall Research Workflow

1. Fit $M_0$ (OU) và $M_1$ (LSN) bằng maximum likelihood trên từng chuỗi gốc, rồi tính $\delta_{\mathrm{obs}}$.
2. Mô phỏng 500 chuỗi từ mỗi mô hình với tham số đã fit. Trong Figs. 2b–4b, các quỹ đạo bootstrap cùng bắt đầu từ giá trị quan sát đầu của bộ tương ứng.
3. Fit lại cả hai mô hình trên mỗi chuỗi mô phỏng, tổng cộng $2\times2\times500=2000$ lượt fit lại mỗi bộ. Tính $\delta$ và hai điểm $\tau$ từ variance và autocorrelation trên các chuỗi bootstrap.
4. So sánh phân phối theo nhãn mô hình sinh dữ liệu và quét ngưỡng điểm số để dựng ROC cho từng chỉ báo. Đối chiếu TPR ở FPR mục tiêu và FPR ở TPR mục tiêu. (§§3.5, 3.8, 4.2, 5, Figs. 2–8, Tables 1–2.)

### 5.2. Base Model or Dataset

Mô hình sinh chuỗi chuẩn là quá trình Markov sinh–tử thời gian liên tục của quần thể, dựa trên mô hình over-exploitation [52, 53]. Trạng thái $n$ là số cá thể và $P(n,t)$ là xác suất của trạng thái đó. $b_n,d_n$ là cường độ biến cố sinh và tử theo Eqs. (4.1)–(4.3).

$$
\frac{dP(n,t)}{dt}=b_{n-1}P(n-1,t)+d_{n+1}P(n+1,t)-(b_n+d_n)P(n,t),
\quad b_n=\frac{eKn^2}{n^2+h^2},\quad d_n=en+a_t.
$$

Hai chuỗi còn lại là một replicate thí nghiệm *Daphnia magna* trong chemostat H6 và đoạn deuterium Antarctic/Vostok trước Glaciation III. Chuỗi H6 được chọn vì đã thể hiện variance tăng trong giai đoạn can thiệp. Deuterium sau tiền xử lý là proxy quan sát, bản thân biến ổn định khí hậu và forcing tương ứng vẫn chưa được đo trong thiết kế này. Bảng theo bộ dữ liệu nằm ở §13. (§4.1, Figs. 2a–4a, refs. [5, 16, 54].)

### 5.3. Model Assumptions

- OU mô tả hồi phục tuyến tính quanh một cân bằng hút với hệ số và noise amplitude không đổi. LSN giả định nhánh cân bằng hút dịch chuyển và lực hồi phục yếu dần dưới forcing tuyến tính. Đoạn fit nằm trong miền nhánh tồn tại và diffusion thực, $r_t\ge0$, $\phi(t)\ge0$. (§§3.1–3.3.)
- Trong các mô hình fit, tác giả dùng Brownian diffusion và conditional transition Gaussian. Noise của LSN tỉ lệ với $\sqrt{\phi(t)}$, lấy cảm hứng từ demographic stochasticity. Chuỗi sinh–tử dùng các biến cố rời rạc, phi tuyến và noise nhân khẩu học dạng jump. Hai lớp noise thuộc hai bước khác nhau của kiểm định. (§§3.2, 4.1, 6.)
- **AI-generated interpretation.** Likelihood điều kiện trên $x_{i-1}$ giả định biến đưa vào fit đủ đại diện cho trạng thái Markov, với observational error chưa được mô hình hóa riêng. Rolling statistics giả định tín hiệu gần dừng trong mỗi cửa sổ. Nội suy có thể đổi autocorrelation. (§§2.2, 3.3, 4.1.)

### 5.4. Model Construction and Modification

| Component              | Original structure                                                               | Modification                                                                                                                                       | Scientific purpose                                                                | Source                                   |
| ---------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | ---------------------------------------- |
| LSN                    | Normal form saddle-node                                                          | Dịch bằng $\theta$, tuyến tính hóa gần nhánh hút, thêm Brownian diffusion và forcing $r_t=r_0-mt$                                    | Viết likelihood cho động lực suy giảm ổn định trước fold                | §3.2, Eqs. (3.1)–(3.3)                 |
| OU                     | Hồi phục tuyến tính liên tục, tương tự AR(1) khi lấy mẫu đều        | Dùng drift và diffusion cố định. Khi $m=0$, các hệ số hằng của LSN có thể được tái tham số hóa thành OU trong biểu diễn SDE | Null giữ phụ thuộc thời gian                                                  | §§3.2, 3.5, Eq. (3.4)                  |
| Birth–death benchmark | Over-exploitation với tăng trưởng và mất cá thể phụ thuộc trạng thái | Mô phỏng từng biến cố và tăng $a_t$ tuyến tính                                                                                          | Kiểm tra detector cục bộ khi nguồn sinh dữ liệu phi tuyến và phi Gaussian | §4.1, Eqs. (4.1)–(4.3), refs. [52, 53] |

### 5.5. Research and Experimental Design

Mô phỏng chính dùng $n_0=730$, $e=0.5$, $K=1000$, $h=200$, $a_t=100+0.09t$ và 40 điểm cách đều. **To verify:** §4.1 ghi khoảng $t=0$ đến $500$, trong khi Fig. 2a có trục tới $1000$, tương tự Fig. 6a–b. Preprint cũng có sai khác này ở PDF pp. 13–14. Cần xác minh khoảng mô phỏng và đơn vị của trục bằng dữ liệu hoặc mã đúng phiên bản. Fig. 6a minh họa một chuỗi ổn định bằng mô phỏng. Đối chứng cho ROC là các chuỗi bootstrap từ OU fit cho từng bộ. H6 có 16 điểm và Glaciation III có 121 điểm sau tiền xử lý. Phân tích dùng một cỡ cửa sổ bằng nửa chuỗi. Quét có hệ thống lịch lấy mẫu, cỡ cửa sổ và profile forcing trong ba ví dụ chính: `Not reported`. (§§4–5, Figs. 2a, 6a–b.) [Preprint arXiv:1204.6231](https://arxiv.org/pdf/1204.6231)

### 5.6. Transition Definition and Criteria

- **Ngưỡng lý thuyết.** Fold của normal form là $r_t=0$, tại đó hai cân bằng trùng nhau. $t_*=r_0/m$ là thời điểm ngoại suy của forcing tuyến tính nếu $m>0$. **AI-derived interpretation** từ Eq. (3.3). Bài không báo cáo độ chính xác của $t_*$ như một forecast.
- **Ngưỡng trong mô hình sinh–tử.** Cặp cân bằng của drift tất định $b_n-d_n$ mất tại fold. Từ Eqs. (4.2)–(4.3) và tham số §4.1, giải $b_n=d_n$, $\partial_n(b_n-d_n)=0$ ở nhánh quần thể cao cho $n_*\approx360.22$, $a_*\approx202.08$, $t_*\approx1134.17$ theo đơn vị của forcing. Đây là phép tính từ phương trình in, chưa tái lập mô phỏng và chưa xác định thời điểm stochastic escape.
- **Ngưỡng operational.** Điểm số vượt cutoff được gọi là EWS dương. Nhãn đúng/sai trên ROC do mô hình sinh chuỗi bootstrap xác định. Bài có mốc tham chiếu hồi cứu là crash của H6 và Glaciation III. Tiêu chí định lượng để gán thời điểm crash, thời điểm first passage và lead time của từng cảnh báo: `Not reported` trong §§4–5.

### 5.7. Mechanism Investigation

Saddle-node được xác định bằng cấu trúc cân bằng của normal form và được thiết kế trong mô hình sinh–tử. Đây là **B-tipping** ở mức cấu trúc động lực. **N-tipping** được nêu ở §2.1 như một giải thích thay thế, khi nhiễu đưa hệ qua biên basin. Trong chuỗi sinh–tử có cả nhiễu và forcing, bài chưa lượng hóa chuyển trước fold do noise hoặc so sánh cơ chế B–N bằng can thiệp tách yếu tố. Forcing thay đổi nhanh hoặc phi tuyến được nêu như lý do EWS có thể thất bại. Bài chưa kiểm tra R-tipping theo nghĩa mất khả năng bám theo attractor khi thay đổi tốc độ dưới ngưỡng bifurcation. (§§2.1, 3.2, 4.1, 6.)

### 5.8. Mathematical and Computational Methods

Với $\Delta_i=t_i-t_{i-1}$, transition density của OU có trung bình $\theta+(x_{i-1}-\theta)e^{-r\Delta_i}$ và phương sai $\frac{\sigma^2}{2r}(1-e^{-2r\Delta_i})$. LSN dùng Gaussian transition với moment ở cuối khoảng $[t_{i-1},t_i]$ sau tích phân từ điều kiện đầu tại §04. Likelihood có điều kiện nhân các transition densities, tương đương cộng log-density. Cách viết này cho phép dùng trực tiếp $\Delta_i$ khác nhau trong mô hình SDE. (Eqs. (3.5), (3.8)–(3.11).)

| Method                                           | Scientific purpose                                                          | Implementation logic                                                                                                                                                                       | Assumptions                                                                                                                         | Source                    |
| ------------------------------------------------ | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| Conditional maximum likelihood                   | Khớp từng giả thuyết với chuỗi có timestamp                          | Cộng log transition density qua từng cặp liên tiếp. OU có Gaussian moments giải tích, LSN tích phân moment bằng `lsoda` trong R                                               | Trạng thái quan sát đủ cho mô hình Markov. LSN dùng thời gian tuyệt đối và khoảng quan sát                           | §3.3, Eqs. (3.5)–(3.11) |
| Deviance                                         | Đo mức tăng fit khi dùng LSN                                            | $\delta=2(\ell_{1,\max}-\ell_{0,\max})$                                                                                                                                                  | MLE cho hai giả thuyết composite. Bootstrap cho phân phối thực nghiệm                                                         | §§3.4–3.5, Eq. (3.12)  |
| Parametric bootstrap dưới cả hai giả thuyết | Ước lượng phân phối điểm số khi ổn định và khi tiến gần fold | Mô phỏng từ từng fit, refit hai mô hình trên mỗi replicate, dùng cùng tập replicate cho các điểm số                                                                         | Phân phối sai số phụ thuộc hai mô hình đã fit, lịch lấy mẫu và lựa chọn preprocessing                                | §§3.5, 4.2, 5           |
| Rolling variance và lag-1 autocorrelation       | Tạo baseline EWS tổng hợp                                                | Cửa sổ trượt dài bằng nửa chuỗi. Tính $\tau$ giữa chỉ báo và thời gian                                                                                                     | Lấy mẫu đều hoặc đã đưa về lưới đều. Kiểm định Kendall độc lập thông thường dễ sai khi cửa sổ chồng lấn | §§2.2–2.4, 5           |
| ROC                                              | Định lượng trade-off                                                    | Với score $S$ càng lớn càng nghiêng về $M_1$, $\mathrm{FPR}(c)=P_0(S>c)$, $\mathrm{TPR}(c)=P_1(S>c)$, $\mathrm{FNR}=1-\mathrm{TPR}$. Ước lượng bằng tỷ lệ replicate | Tỷ lệ có điều kiện theo mô hình sinh dữ liệu. Dùng cùng chiều ngưỡng cho cả hai phân phối                         | §3.8, Figs. 1, 5, 8      |

### 5.9. Data Analysis, Detection and Prediction

Glaciation III được nội suy tuyến tính và detrend bằng Gaussian kernel để tiếp cận phân tích đã công bố. Cửa sổ detrend của Dakos et al. được chọn thủ công nên việc xử lý chưa trùng hoàn toàn. Chi tiết bandwidth trong bài này: `Not reported` tại §4.1. Mô phỏng và H6 không dùng bước detrend đó. Với mỗi ví dụ, chuỗi gốc được dùng để fit, rồi ROC được ước lượng trên chuỗi sinh từ mô hình đã fit. Tập kiểm thử độc lập, cập nhật chỉ dùng tiền tố dữ liệu theo thời gian, dự báo xác suất sự kiện theo horizon và phân phối lead time: `Not reported` trong §§3–5.

**AI-generated interpretation.** Kết quả định lượng năng lực **phát hiện động lực suy giảm ổn định trong một đoạn dữ liệu** theo cặp mô hình đã chọn. Một nghiên cứu dự báo sự kiện cần ước lượng riêng thời điểm hoặc xác suất chuyển trạng thái trong một horizon, rồi đánh giá ngoài mẫu. $\delta$, TPR và FPR tự chúng chưa cho posterior của fold, xác suất crash hoặc giá trị tiên đoán dương khi sự kiện hiếm. (Eq. (3.12), §§3.5–3.8, 4.2.)

### 5.10. Validation Strategy

- Dẫn xuất cục bộ và Gaussian transitions tạo cơ sở tính likelihood. Bước này xác định mô hình dùng để suy luận. (§§3.2–3.4.)
- Chuỗi sinh–tử là thử nghiệm số ngoài họ Gaussian, cho thấy tính khả thi ở một thiết lập phi tuyến có nhiễu jump. (§4.1, Figs. 2, 5, 8.)
- H6 là tái phân tích một replicate từ thí nghiệm đối chứng đã công bố. Glaciation III là tái phân tích hồ sơ quan sát đã biết sự kiện. Các ROC báo cáo cho cả hai đến từ bootstrap có điều kiện trên từng chuỗi, với 500 replicate mỗi giả thuyết. (§§4–5.)

### 5.11. Reproducibility

Tác giả cung cấp gói R `earlywarning`. Đã kiểm tra README, thư mục data có `chemostat.rda`, `glaciation.rda`, `ibms.rda`, `manuscript_data.rda`, mã ví dụ H6 xác nhận 500 vòng so sánh, và đoạn mã tính moment LSN. README trỏ đến `inst/examples` và dependency `populationdynamics` cho mô phỏng cá thể. GitHub có release `published` tại commit `076029c`. Chưa chạy release, chưa đối chiếu đầy đủ tham số fit, seed, backend sinh quỹ đạo và quy ước lấy các điểm ROC trong bảng. Để tái lập, cần ưu tiên khóa phiên bản, đối chiếu mốc $0–500$ với Fig. 2a, xử lý sai khác moment LSN và xác nhận điều kiện biên của mô hình sinh–tử. **Reproduction status:** đã kiểm tra nguồn mã và dữ liệu, chưa chạy tái lập. [Kho mã](https://github.com/cboettig/earlywarning) · [Dữ liệu](https://github.com/cboettig/earlywarning/tree/master/data) · [Ví dụ H6](https://rdrr.io/github/cboettig/earlywarning/f/inst/examples/chemostat.Rmd) · [Release](https://github.com/cboettig/earlywarning/releases)

## 06. Results and Scientific Evidence

### Main Results

1. **Likelihood cho mức phân biệt rất khác nhau giữa các chuỗi.** $\delta_{\mathrm{obs}}$ đều nghiêng về LSN, nhưng phân phối bootstrap còn chồng lấn ở mô phỏng và H6. Glaciation III cho phân tách rõ nhất, với một ngưỡng không ghi nhận lỗi trong 500 replicate từ mỗi mô hình. Đây là sai số quan sát trong benchmark hữu hạn. (§4.2, Figs. 2c–5.)
2. **Xu hướng EWS rõ ở một chuỗi vẫn có thể là báo động giả.** Chuỗi ổn định minh họa có $\tau=0.70$ cho autocorrelation. Hai chỉ báo dạng $\tau$ có ROC gần đường chéo cho H6 và Glaciation III theo các mô hình đã fit. Variance có sức phân biệt tốt hơn autocorrelation trong mô phỏng. (§5, Figs. 6–8.)
3. **Lựa chọn phương pháp phụ thuộc điểm vận hành.** Ở FPR 5%, likelihood bắt được nhiều chuỗi dương hơn variance trong cả ba ví dụ. Ở TPR 90%, lợi thế thuộc về likelihood cho H6 và Glaciation III, còn variance có FPR thấp hơn 6 điểm phần trăm trong mô phỏng. (Tables 1–2.)

### Original Figure and Table Analysis

| Hình hoặc bảng | Biến, trục và cách đọc                                                                                                                                                                                   | Điều được hỗ trợ                                                                                                                                                                                  | Vị trí            |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| Fig. 1            | (a) score giả định theo đơn vị tùy ý và density. Xanh dương là ổn định, đỏ là tiến tới transition. (b) FPR trục ngang, TPR trục dọc. Ngưỡng tăng từ trái sang phải theo các cột | Vùng đuôi phải của cả hai phân phối tạo ROC khi score cao là cảnh báo. Caption mô tả TPR ở bên trái ngưỡng, trong khi hình tô đuôi phải và minh họa TPR giảm khi cutoff tăng | p. 2531 / PDF p. 5  |
| Fig. 2            | (a) số cá thể theo thời gian. (b) chuỗi bootstrap null/test theo chỉ số điểm đo, tới 40 điểm. (c) density của $\delta$, đường đứng tại $5.1$, đỏ null và xanh test                  | Hai phân phối chồng lấn dù có forcing tới fold trong mô hình sinh chuỗi. Trục thời gian (a) tới 1000, cần đối chiếu với §4.1                                                          | p. 2532 / PDF p. 6  |
| Fig. 3            | H6: (a) mật độ *Daphnia* theo thời gian, trục in `state/time` không ghi đơn vị. (b) replicate đến 16 điểm. (c) $\delta_{\mathrm{obs}}=6.0$                                                  | Mô hình có thay đổi ổn định fit tốt hơn ở H6, đồng thời còn nhiều chồng lấn giữa hai phân phối                                                                                      | p. 2533 / PDF p. 7  |
| Fig. 4            | Glaciation III: (a) deuterium đã tiền xử lý theo thời gian, trục in `state/time` không ghi đơn vị. (b) replicate gồm 121 điểm. (c) $\delta_{\mathrm{obs}}=83.9$                              | Phân phối test dịch xa phân phối null. Đây là độ phân biệt giữa hai fit trên chuỗi đã xử lý                                                                                           | p. 2534 / PDF p. 8  |
| Fig. 5            | FPR và TPR đều trong $[0,1]$. Đỏ mô phỏng, xanh lá H6, xanh dương Glaciation III                                                                                                                   | ROC mô phỏng và H6 giao nhau quanh FPR 0.2. Glaciation III đạt phân tách gần góc trên trái ở độ phân giải của hình                                                                     | p. 2535 / PDF p. 9  |
| Fig. 6            | Cột (a) ổn định, (b) mô phỏng suy giảm, (c) H6, (d) Glaciation III. Hàng lần lượt là chuỗi, rolling variance và rolling autocorrelation, theo trục thời gian                                   | Xu hướng ở các chuỗi đơn lẻ rất khác nhau. Hệ ổn định có $\tau_{\mathrm{autocorr}}=0.70$, còn mô phỏng suy giảm có $\tau_{\mathrm{autocorr}}=-0.15$                              | p. 2536 / PDF p. 10 |
| Fig. 7            | Boxplots của $\tau\in[-1,1]$, nhóm `acorr` và `var`. Đỏ null, xanh test. Panels (a) H6, (b) Glaciation III, (c) mô phỏng                                                                          | Độ chồng lấn lớn cho đa số trường hợp. Variance trong mô phỏng tách rõ hơn nhưng vẫn có vùng chồng lấn                                                                              | p. 2536 / PDF p. 10 |
| Fig. 8            | ROC trên trục FPR–TPR. Xanh dương variance, đỏ autocorrelation, xanh lá likelihood. Thứ tự panels như Fig. 7                                                                                        | Lợi thế của likelihood rõ ở FPR thấp, với khác biệt theo bộ dữ liệu và điểm vận hành                                                                                                    | p. 2537 / PDF p. 11 |
| Tables 1–2       | Tỷ lệ phần trăm cho variance và likelihood. Table 1 cố định FPR 5%, Table 2 cố định TPR 90%                                                                                                         | Bảng dưới giữ cả hai điểm vận hành, gồm trường hợp variance có FPR thấp hơn likelihood                                                                                                   | p. 2537 / PDF p. 11 |

### Quantitative Results

| Result                                                |                                                                                                     Value | Unit                | Conditions                                                                      | Source              |
| ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------: | ------------------- | ------------------------------------------------------------------------------- | ------------------- |
| Deviance quan sát, mô phỏng / H6 / Glaciation III  |                                                                                          5.1 / 6.0 / 83.9 | Không thứ nguyên | Mỗi giá trị từ fit trên chuỗi gốc tương ứng                           | §4.2, Figs. 2c–4c |
| TPR mô phỏng, variance / likelihood                 |                                                                                                   25 / 61 | %                   | FPR 5%, bootstrap hai mô hình                                                 | Table 1             |
| TPR H6, variance / likelihood                         |                                                                                                  5.0 / 34 | %                   | FPR 5%, bootstrap hai mô hình                                                 | Table 1             |
| TPR Glaciation III, variance / likelihood             |                                                                                                 5.4 / 100 | %                   | FPR 5%, bootstrap hai mô hình                                                 | Table 1             |
| FPR mô phỏng, variance / likelihood                 |                                                                                                   49 / 55 | %                   | TPR 90%, bootstrap hai mô hình                                                | Table 2             |
| FPR H6, variance / likelihood                         |                                                                                                   81 / 35 | %                   | TPR 90%, bootstrap hai mô hình                                                | Table 2             |
| FPR Glaciation III, variance / likelihood             |                                                                                                    93 / 0 | %                   | TPR 90%, bootstrap hai mô hình                                                | Table 2             |
| $\tau$ variance / autocorrelation của từng chuỗi | Ổn định: −0.70 / 0.70. Mô phỏng suy giảm: 0.22 / −0.15. H6: 0.72 / 0. Glaciation III: 0.93 / 0.64 | Không thứ nguyên | Tính trên một chuỗi mỗi kịch bản, tách biệt với phân phối bootstrap | Fig. 6a–d          |

### Claim–Evidence Mapping

| Scientific claim                                                                | Supporting evidence                                                                          | Evidence type                                                           | Evidence origin                                                            | Source location                 |
| ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------- |
| Lực hồi phục suy yếu khi nhánh hút tiến về fold                         | Normal form và đạo hàm tại cân bằng hút                                              | Analytical result của normal form                                      | Nền tảng secondary, triển khai LSN original                             | §§2.1, 3.2, Eqs. (3.1)–(3.3) |
| Có thể thấy autocorrelation tăng ở hệ ổn định                          | $\tau=0.70$ trên chuỗi ổn định, phân phối $\tau$ dưới null rộng                | Numerical simulation                                                    | Original                                                                   | Fig. 6a, Fig. 7, §5            |
| Lượng thông tin để phân biệt hai mô hình khác nhau theo bộ dữ liệu | Mức chồng lấn của deviance và các ROC tương ứng                                     | Computational validation, statistical inference                         | Original. Hai chuỗi thực nghiệm/quan sát lấy từ nghiên cứu trước | Figs. 2–5, §4.2               |
| Lợi thế của likelihood phụ thuộc FPR/TPR mục tiêu                        | Kết quả của hai bảng cho cả ba bộ dữ liệu                                            | Computational validation                                                | Original                                                                   | Fig. 8, Tables 1–2             |
| Có collapse dưới can thiệp H6 và có sự kiện cổ khí hậu làm mốc     | H6 từ Drake & Griffen, Glaciation III từ phân tích Dakos et al. trên hồ sơ lõi băng | Controlled experiment và observational evidence ở công trình nguồn | Secondary. Fit/ROC trên dữ liệu đó là original của bài này        | §4.1, refs. [5, 16, 54]        |

### Scope of Mechanism Verification

Fold có căn cứ giải tích trong normal form và được xây vào benchmark sinh–tử. H6 hỗ trợ liên hệ giữa can thiệp và suy giảm quần thể, còn Glaciation III cho minh họa hồi cứu từ một proxy. Khác biệt likelihood cho biết độ phù hợp tương đối giữa hai mô hình trong từng ví dụ. Biến động của nhiễu, drift trung bình, ngoại lực đột ngột và stochastic escape vẫn là giải thích cần kiểm tra riêng trước khi quy kết cơ chế ở hệ thực. (§§2.1, 3.1, 4.1–4.2, 6.)

## 07. Discussion and Authors' Limitations

- Saddle-node với forcing thay đổi từ từ là trường hợp thuận lợi cho hai nhóm EWS. Tác giả nhấn mạnh khả năng bỏ sót cao ngay cả trong bối cảnh đó và yêu cầu kiểm tra model adequacy trước khi áp dụng. (§6.)
- Chuỗi mô phỏng phi tuyến và noise Poisson cho một ví dụ khả quan khi fit LSN Gaussian. Ước lượng của H6 và mô phỏng vẫn có đánh đổi sai số rõ do lượng dữ liệu và cường độ tín hiệu, trong khi hồ sơ cổ khí hậu cho phân biệt mạnh hơn. (§§4.2, 6.)
- AIC có thể xếp hạng độ phù hợp có phạt số tham số, còn sensitivity và FPR cần phân phối điểm số đã hiệu chuẩn. Tác giả đề xuất dùng ROC để đánh giá liệu thiết kế lấy mẫu có đủ power tại điểm vận hành quan tâm. (§§3.6–3.8, 6.)

## 08. Critical Evaluation

**AI-generated interpretation.**

- **So sánh công bằng trên cùng chuỗi mô phỏng.** Hai họ score được đánh giá với cùng cặp mô hình sinh và cùng sampling design. Tuy nhiên, benchmark ROC tái sử dụng các giả định của score likelihood. Mô phỏng sinh–tử kiểm tra một lần sai dạng ở chuỗi gốc, còn sai số báo cáo vẫn được ước lượng chủ yếu từ OU/LSN được fit. Cần một tập quỹ đạo sinh–tử độc lập dưới cả forcing ổn định và suy giảm để đo sai số thực của detector trong họ đó. (§§3.5, 4.1–4.2, 5.)
- **Null quá hẹp cho nhiều ứng dụng.** Hệ có mean drift, noise amplitude đổi, periodicity, thay đổi chế độ đo hoặc ngoại lực vẫn có thể tạo $\delta$ lớn. Nếu cả hai mô hình khớp kém, ROC bootstrap vẫn có thể đẹp cho hai họ giả định. Tiền xử lý deuterium và lựa chọn H6 còn hạn chế khả năng khái quát. Số điểm, độ mạnh tín hiệu, cơ chế và preprocessing khác đồng thời giữa ba ví dụ, nên Fig. 5 chưa cô lập hiệu ứng cỡ mẫu. (§§2.1–2.4, 3.1, 4.1–4.2.)
- **Bất định của sai số ước lượng.** ROC dùng plug-in MLE và 500 replicate mỗi lớp. Số lỗi quan sát bằng 0 vẫn tương thích với xác suất lỗi dương. Bài chưa báo cáo khoảng bất định ROC, ảnh hưởng của tham số ước lượng, hoặc xác suất cảnh báo đúng theo tần suất nền của sự kiện. Khi điều chỉnh ngưỡng lặp qua nhiều thời điểm, FPR cả phiên theo dõi cũng cần được tính lại. (§§3.5–3.8, 4.2.)
- **Cách đọc likelihood và AIC.** §4.2 gọi ưu thế AIC là “reject” null. Chênh lệch AIC chỉ xếp hạng ứng viên, còn kết luận ở một mức lỗi cần quy tắc hiệu chuẩn. $\delta$ là tổng chênh log-density trên các bước thời gian. Độ dài và cấu trúc quan sát có thể ảnh hưởng độ lớn của nó, nên $83.9$ không thể dùng trực tiếp như thước đo khoảng cách đến fold. Với mô hình nested và tối ưu toàn cục, $\delta\ge0$. Phần density vẽ sang miền âm trong Figs. 2c–4c cần đối chiếu giá trị bootstrap thô và thao tác smoothing hoặc fit trước khi kết luận có replicate âm. (§§3.4–3.6, 4.2.)
- **Tái lập.** Có công thức, tham số sinh dữ liệu và mã R công khai. Sai khác hệ số moment, thang thời gian mô phỏng và phía đuôi trong caption Fig. 1 cần ghi rõ trong triển khai. Xem §§04, 05.5, 05.11 và bảng hình. [Mã đi kèm](https://github.com/cboettig/earlywarning)

## 09. Scientific and Methodological Insights

- Trực giác động lực nằm ở **tốc độ hồi phục**. Autocorrelation phụ thuộc cả $\kappa$ và khoảng lấy mẫu $\Delta$, còn variance phụ thuộc $\kappa$ và mức noise. Cùng một mức CSD có thể tạo các chuỗi quan sát rất khác nhau khi cadence, noise hoặc phép chiếu trạng thái đổi. (§§2.2, 3.2–3.3. Diễn giải từ OU và LSN.)
- Để đo sai số cho một score có nhiều bước ước lượng, mô phỏng cả quy trình rồi fit lại ở mỗi replicate. Cùng benchmark có thể hiệu chuẩn likelihood, variance, autocorrelation hoặc một dynamical feature mới ở cùng FPR mục tiêu. (§§3.5, 5.)
- Báo cáo cả TPR ở FPR mục tiêu và FPR ở TPR mục tiêu khi đường ROC có thể cắt nhau. Tables 1–2 minh họa việc chọn chỉ báo thay đổi theo chi phí bỏ sót và báo động giả. (§§3.7–3.8, 5.)

## 10. Relevance to My Research

**AI-generated interpretation.** Thành phần chuyển giao trực tiếp cho *Nonlinear Time Series Analysis of Biomedical Signals* là cách định lượng sai số khi suy ra thay đổi stability từ một tín hiệu hữu hạn. Một ứng dụng trong hướng *Mechanistic Modeling and Early-Warning Indicators of Physiological State Transitions* có thể dùng tín hiệu trước onset của giấc ngủ làm ví dụ phương pháp, với mốc trạng thái từ dữ liệu gán nhãn độc lập. Giả thuyết CSD hoặc fold cần được kiểm tra theo động lực và dữ liệu của chính hệ sinh lý.

| Thành phần                           | Thiết kế ứng viên                                                                                                                                   | Điều kiện cần kiểm tra                                                                                                                         |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mô hình trạng thái và quan sát   | Fit latent state có recovery rate cố định hoặc biến thiên, cùng observation model cho EEG feature hoặc đại lượng sinh lý đã chọn       | Identifiability giữa latent recovery rate, thay đổi mean, observation noise và biến thiên theo người                                        |
| Null và cơ chế cạnh tranh          | Dùng null với drift/chu kỳ sinh lý hoặc noise biến thiên, rồi bổ sung các mô hình cơ chế cụ thể nếu có căn cứ sinh lý              | Cần dữ liệu đủ dài trước onset, đoạn ổn định tương ứng, thông tin cadence, artifacts, protocol và mốc onset độc lập           |
| Đánh giá cảnh báo theo thời gian | Chấm điểm trên tiền tố kết thúc trước từng mốc, chọn cutoff trong tập phát triển, kiểm tra trên người hoặc đêm được giữ lại | Cần số phiên có và không có sự kiện, ghi lead time từ cảnh báo đầu tới onset, missed-event rate và false alarms mỗi giờ theo dõi |

**Câu hỏi nghiên cứu ứng viên.** Với cùng mức báo động giả theo thời gian, mô hình recovery rate biến thiên có cho lead time hữu dụng hơn variance/autocorrelation khi thử trên người mới? Có thể phân biệt CSD với thay đổi mean hoặc noise của observation bằng một tín hiệu đơn kênh, hay cần thêm observable để nhận dạng ổn định cục bộ?

## 11. Literature Connections

| Reference                                                                                                                                                                               | Lý do đọc                                                                                           | Mức kiểm tra trong phiên                                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Marten Scheffer et al. (2009), *Early-warning signals for critical transitions* [4]                                                                                                   | Nền tảng CSD và các EWS mà bài chuyển thành bài toán kiểm định                            | Kiểm tra citation trong paper và hồ sơ có sẵn trong knowledge base. Full text `Not reviewed` trong lần này. [DOI](https://doi.org/10.1038/nature08227)                     |
| John M. Drake & Blaine D. Griffen (2010), *Early warning signals of extinction in deteriorating environments* [5]                                                                     | Xác minh protocol H6, thao tác can thiệp và cách lựa chọn đoạn chuỗi                         | Kiểm tra metadata và abstract trực tiếp. Full text `Not reviewed`. [PubMed](https://pubmed.ncbi.nlm.nih.gov/20827269/)                                                         |
| Vasilis Dakos, Marten Scheffer, Egbert H. van Nes, Victor Brovkin, Vladimir Petoukhov & Hermann Held (2008), *Slowing down as an early warning signal for abrupt climate change* [16] | Truy nguồn Glaciation III, nội suy, detrending và AR(1)                                             | Kiểm tra metadata và abstract trực tiếp. Full text `Not reviewed`. [PubMed](https://pubmed.ncbi.nlm.nih.gov/18787119/)                                                         |
| Christian Kuehn (2011), *A mathematical framework for critical transitions: Bifurcations, fast–slow systems and stochastic dynamics* [39]                                            | Nối normal form, fast–slow dynamics và ảnh hưởng của noise. Ref. [39] dùng tiêu đề preprint | Đối chiếu citation trong paper với metadata bản xuất bản trong knowledge base. Full text `Not reviewed` trong lần này. [DOI](https://doi.org/10.1016/j.physd.2011.02.012) |
| Alan Hastings & Derin B. Wysham (2010), *Regime shifts in ecological systems can occur with no warning* [30]                                                                          | Xem trường hợp đối chứng khi transition không mang dấu hiệu saddle-node điển hình          | Kiểm tra metadata và abstract tại publisher. Full text `Not reviewed`. [DOI](https://doi.org/10.1111/j.1461-0248.2010.01439.x)                                                  |
| Carl Boettiger & Alan Hastings (2012), *Early warning signals and the prosecutor’s fallacy*                                                                                          | Công trình tiếp nối về bias khi chọn chuỗi hồi cứu vì đã quan sát thấy transition        | Kiểm tra metadata và abstract trực tiếp. Full text `Not reviewed`. [DOI](https://doi.org/10.1098/rspb.2012.2085)                                                               |

## 12. Future Investigation

- **Tác giả đề xuất, §§3.8 và 6.** Dùng ROC để thiết kế sampling effort, kiểm tra model adequacy và chọn mức nhạy phù hợp với chi phí báo động giả hoặc bỏ sót.
- **AI-generated interpretation.** Khi tái lập, bắt đầu với H6 để kiểm tra dấu của $\delta$, chiều ngưỡng ROC và sự khác biệt giữa công thức SDE với mã moment. Sau đó dùng bộ `ibms.rda` để xác nhận cadence, thang thời gian và hai điểm vận hành được công bố.
- **AI-generated interpretation.** Mở rộng theo factorial design với độ dài quan sát, sampling interval, tốc độ forcing và mức noise được thay đổi độc lập. Thêm null có noise không dừng hoặc mean drift, và một nhánh N-tipping để đo sai số nhận dạng cơ chế. Sau khi phân biệt được các kịch bản này, đánh giá lead time bằng chuỗi tiền tố và dữ liệu giữ lại. (§§2.1–2.4, 3.8, 4.2, 6.)

## 13. Systematic Data Extraction

| Extraction field                | Extracted information                                                                                                                                                          | Source location                                                                      |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Article type                    | Original research về phương pháp, mô phỏng và tái phân tích                                                                                                          | Publisher, §§3–5                                                                  |
| Study design                    | So sánh detector trong một ví dụ mô phỏng và hai chuỗi có sẵn, với parametric bootstrap theo mỗi fit                                                               | §§3.5, 4–5                                                                        |
| Research problem                | Định lượng báo động giả và bỏ sót của EWS trước một critical transition                                                                                         | Abstract, §§1–2                                                                   |
| Research objectives             | So sánh deviance với rolling variance và autocorrelation theo ROC                                                                                                           | §§3.4–3.8, 5                                                                      |
| Application domain              | Population ecology và paleoclimatology                                                                                                                                        | §4.1                                                                                |
| Investigated phenomenon         | Critical slowing down khi tiến chậm về fold, khả năng phân biệt với ổn định                                                                                         | §§2.1, 3.2                                                                         |
| Tipping mechanism               | B-tipping là cơ chế mục tiêu. N-tipping được nêu như cơ chế thay thế                                                                                              | §§2.1, 3.2, 4.1                                                                    |
| Mechanism identification status | Fold có cấu trúc giải tích và được đưa vào mô phỏng. Hai chuỗi thực dùng để so sánh fit, với cơ chế còn bất định                                    | §§3.2, 4, 6                                                                        |
| Theoretical framework           | Saddle-node normal form, linear SDE, composite model comparison, ROC                                                                                                           | §3                                                                                  |
| Dynamical model                 | OU, LSN và mô hình cá thể sinh–tử                                                                                                                                       | Eqs. (3.1)–(3.4), (4.1)–(4.3)                                                      |
| Model origin                    | Normal form theo [25, 39], OU làm null, over-exploitation theo [52, 53]                                                                                                       | §§3.2, 4.1                                                                         |
| Model modifications             | Dịch cân bằng, tuyến tính hóa, thêm diffusion và $r_t=r_0-mt$. Mô hình sinh–tử dùng forcing $a_t$ tăng tuyến tính                                          | §§3.2, 4.1                                                                         |
| State variables                 | $X_t$ trong SDE, $n$ và phân phối $P(n,t)$ trong mô hình sinh–tử                                                                                                  | §§3.2, 4.1                                                                         |
| Observable variables            | Số cá thể mô phỏng, mật độ Daphnia, proxy deuterium sau tiền xử lý                                                                                                  | Figs. 2a–4a, §4.1                                                                  |
| Attractor type                  | Cân bằng hút của hệ tất định tương ứng. Ở LSN, nhánh hút tức thời $\theta+\sqrt{r_t}$                                                                        | §§2.1, 3.2                                                                         |
| Control parameters              | $r_t,r_0,m$ trong LSN, $a_t$ trong sinh–tử, $r$ cố định trong OU                                                                                                    | Eqs. (3.1)–(3.4), (4.3)                                                             |
| External forcing                | $r_t$ giảm tuyến tính trong LSN, $a_t$ tăng tuyến tính trong mô phỏng. H6 có can thiệp, forcing Glaciation III chưa được mô hình hóa riêng               | §§3.2, 4.1                                                                         |
| Stochastic noise                | Brownian diffusion trong fit. Biến cố sinh–tử dạng jump trong benchmark                                                                                                   | §§3.2, 4.1                                                                         |
| Transition definition           | Mất cân bằng hút tại saddle-node trong mô hình mục tiêu                                                                                                               | §§2.1, 3.2                                                                         |
| Transition criterion            | $r_t=0$ về lý thuyết. Cutoff của score cho cảnh báo, nhãn ROC theo mô hình sinh replicate. Lead time sự kiện: `Not reported`                                    | Eq. (3.3), §§3.5–3.8, 4–5                                                        |
| Analysis methodology            | Conditional Gaussian MLE, `lsoda` cho LSN, bootstrap, Kendall’s $\tau$, ROC                                                                                               | §§3.3–3.8, 5                                                                      |
| EWS / Predictors                | Likelihood deviance, $\tau$ của rolling variance và lag-1 autocorrelation                                                                                                  | Eq. (3.12), §5, Figs. 6–8                                                          |
| Validation strategy             | Mô phỏng phi Gaussian, một chuỗi thí nghiệm và một chuỗi quan sát để fit, bootstrap để đánh giá độ phân biệt                                              | §§4–6                                                                             |
| Evidence type                   | Analytical result, numerical simulation, computational validation, statistical inference. Dữ liệu gốc từ controlled experiment và observational record                    | §§3–6                                                                             |
| Evidence origin                 | Phương pháp, phân tích và mô phỏng là original. Dữ liệu H6 và deuterium đến từ nguồn secondary                                                                 | §§3–5, refs. [5, 16, 54]                                                          |
| Main scientific findings        | Xu hướng EWS có thể mạnh ở hệ ổn định. Lợi thế likelihood phụ thuộc bộ dữ liệu và điểm vận hành                                                          | Figs. 5–8, Tables 1–2                                                              |
| Main quantitative results       | 500 replicate/mô hình/bộ dữ liệu. Ở FPR 5%, TPR likelihood là 61%, 34%, 100% cho mô phỏng, H6 và Glaciation III. Ở TPR 90%, FPR likelihood lần lượt 55%, 35%, 0% | §§3.5, 4.2, Tables 1–2                                                            |
| Authors' limitations            | Trường hợp thuận lợi gần saddle-node, phụ thuộc model adequacy, cường độ tín hiệu, lượng dữ liệu và giả định forcing                                     | §§2.1–2.5, 3.2, 6                                                                 |
| Alternative explanations        | Ngoại lực đột ngột, stochastic escape, forcing nhanh hoặc phi tuyến, bifurcation khác và thay đổi variance do nguyên nhân khác                                   | §2.1, §3.1                                                                         |
| Author-identified research gaps | Thiếu ước lượng power, báo giả, bỏ sót và dữ liệu tối thiểu cho thiết kế cảnh báo                                                                            | §§2.5, 3.8, 6                                                                      |
| Code availability               | Mã R công khai, release `published` đã xác minh                                                                                                                         | §6. [GitHub](https://github.com/cboettig/earlywarning)                               |
| Data availability               | Các R data objects của phân tích nằm trong package                                                                                                                        | §4, §6. [Thư mục data](https://github.com/cboettig/earlywarning/tree/master/data) |
| Reproduction status             | Đối chiếu bài gốc, hình, bảng và đoạn mã liên quan. Chưa thực thi tái lập                                                                                      | Hồ sơ §§04, 05.11, 06                                                            |
| Research relevance              | Benchmark định lượng detection của EWS cho chuỗi sinh lý hữu hạn, với validation theo thời gian và điều kiện cơ chế cần kiểm tra                            | Hồ sơ §10, AI-generated interpretation                                            |

| Bộ dữ liệu  | Nguồn và đơn vị phân tích                                                     | Dữ liệu vào phân tích                                                        | Điều kiện cần giữ khi so sánh                                                                                             | Source location                           |
| -------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| Simulation     | Một chuỗi số cá thể từ mô hình sinh–tử liên tục                          | 40 điểm đều. $X_0=730$, $e=0.5$, $K=1000$, $h=200$, $a_t=100+0.09t$ | Noise jump nội tại. Khoảng thời gian $0–500$ trong text và trục tới $1000$ tại Fig. 2a cần đối chiếu           | §4.1, Figs. 2, 6a–b                     |
| Chemostat H6   | Một replicate *Daphnia magna* từ Drake & Griffen                                 | 16 điểm mật độ trong giai đoạn can thiệp tới crash                       | Retrospective selection theo variance tăng. Đơn vị trục và chi tiết forcing định lượng: `Not reported` trong §4.1 | §§4.1–4.2, Figs. 3, 6c, ref. [5]       |
| Glaciation III | Một đoạn proxy deuterium của lõi băng Antarctic trong phân tích Dakos et al. | 121 điểm sau nội suy tuyến tính và Gaussian-kernel detrending               | Sự kiện đã biết hồi cứu. Bandwidth và đơn vị trục không ghi tại Fig. 4/§4.1                                      | §§4.1–4.2, Figs. 4, 6d, refs. [16, 54] |

## 14. Personal Research Notes

Awaiting personal research notes.

PDF được giao có 76 highlight tại PDF pp. 1–3 (trang in 2527–2529) và một annotation dạng ghi chú tại PDF p. 9 (trang in 2535, gần đầu §5). Các annotation này không chứa văn bản diễn giải. Các vùng được đánh dấu nằm trong Abstract, Introduction, phần đánh giá summary statistics và phần mở đầu của model-based approach.

## Revision History

- 2026-12-10 — Tạo hồ sơ original research từ bản xuất bản. Đối chiếu metadata, tám hình, hai bảng, annotations và nguồn mã/dữ liệu. Ghi nhận sai khác về moment LSN, khoảng thời gian mô phỏng và caption ROC.
