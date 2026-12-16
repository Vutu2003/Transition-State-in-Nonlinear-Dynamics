---
schema_version: "1.0"

paper_id: Dakos_2024_TippingPointDetectionEarlyWarnings
title: "Tipping point detection and early warnings in climate, ecological, and human systems"
authors:
  - Vasilis Dakos
  - Chris A. Boulton
  - Joshua E. Buxton
  - Jesse F. Abrams
  - Beatriz Arellano-Nava
  - David I. Armstrong McKay
  - Sebastian Bathiany
  - Lana Blaschke
  - Niklas Boers
  - Daniel Dylewsky
  - Carlos López-Martínez
  - Isobel Parry
  - Paul Ritchie
  - Bregje van der Bolt
  - Larissa van der Laan
  - Els Weinans
  - Sonia Kéfi
year: 2024
journal: Earth System Dynamics
volume: "15"
issue: "4"
pages: "1117–1135"
doi: "10.5194/esd-15-1117-2024"
url: "https://esd.copernicus.org/articles/15/1117/2024/"
pdf_path: "paper/27. Tipping point detection and early warnings in climate, ecological, and human systems.pdf"

publisher_article_type: Review
article_type: review
article_subtypes: [empirical-literature-mapping, descriptive-synthesis, narrative-review]
classification_reason: "Bài tổng hợp lý thuyết EWS và tự mã hóa, thống kê mô tả các công bố thực nghiệm đã có. Đóng góp chính là bản đồ tài liệu liên ngành dựa trên bằng chứng về chuyển trạng thái từ các nghiên cứu được dẫn. Phạm vi vượt ra ngoài y sinh, nên hồ sơ thuộc Review_Articles."
classification_confidence: high

research_group: methodological
research_topics: [critical-transitions, tipping-theory, nonlinear-dynamics, nonlinear-time-series-analysis, dynamical-characterization, early-warning-signals, detection, prediction]
application_domains: [ecology, climate-dynamics, health, social-sciences, physical-sciences]
phenomena: [critical-slowing-down, resilience-loss, flickering, regime-shifts, tipping-cascades, committed-response]
tipping_mechanisms: [B-tipping, N-tipping, R-tipping, B-N-interaction, unspecified]
theoretical_concepts: [basin-of-attraction, local-stability, leading-eigenvalue, timescale-separation, partial-observability, spatial-pattern-formation]
dynamical_models: [saddle-node-normal-form, generalized-models, time-varying-AR, threshold-AR, drift-diffusion-jump]
research_methods: [bibliographic-topic-search, empirical-screening, descriptive-statistics, alluvial-plots, rolling-autocorrelation, variance, spatial-statistics, likelihood-comparison, principal-component-analysis, machine-learning]

evidence_types: [literature-synthesis, analytical-result, numerical-simulation, controlled-experiment, observational-evidence, statistical-inference]
evidence_origin: [secondary]

reading_status: unknown
reading_depth: unknown
note_status: source-checked
source_review_scope: "Đọc toàn bộ PDF xuất bản (19 trang), §§1–5, Figs. 1–7, Tables 1–2 và References. Đối chiếu metadata Copernicus và các mục liên quan trong Supplement §§S1–S3 qua bản trích xuất web, gồm quy tắc mã hóa, tần suất EWS, mô tả các hình phụ và các dòng chọn lọc trong Tables S1–S5. Kiểm tra trực tiếp một số nguồn gốc theo §12. Chưa kiểm đếm độc lập toàn bộ phụ lục, tái chạy truy vấn hoặc tái lập các hình."
human_verified: false

date_first_read: null
date_reviewed: "2026-12-13"
last_updated: "2026-12-13"

discovery_source: null
inclusion_reason: "Bản đồ liên ngành về các EWS đã dùng trên dữ liệu thực, các điều kiện để chỉ báo phản ánh resilience, và khoảng cách giữa phát hiện tín hiệu hồi cứu với dự báo chuyển trạng thái."

code_url: null
data_url: "https://doi.org/10.5194/esd-15-1117-2024-supplement"
supplementary_materials:
  - "https://doi.org/10.5194/esd-15-1117-2024-supplement"
correction_or_erratum: null

tags: [early-warning-signals, empirical-literature-map, critical-slowing-down, hindsight-bias, multivariate-resilience, rolling-AR1]
---

# Dakos et al. (2024) — Tipping point detection and early warnings in climate, ecological, and human systems

## 01. Research Overview

Bài hỏi **EWS nào đã được áp dụng trên dữ liệu thực, ở hệ nào, với dữ liệu gì và nghiên cứu gốc báo cáo kết quả ra sao**. Tác giả đi từ lý thuyết critical slowing down (CSD) và các chỉ báo thay thế (§2) đến bản đồ các ứng dụng trong năm lĩnh vực (§3), rồi bàn về các điều kiện làm chỉ báo thất bại và cách cải thiện (§§4–5). Variance và lag-1 autocorrelation phổ biến nhất. Kết quả được mã hóa là *positive* chiếm 67,8% theo §3.4, khớp với 162/239 trên Fig. 6. Phần lớn ứng dụng được thảo luận ở §4.1 là hồi cứu, và tiêu chuẩn đánh giá thay đổi theo nghiên cứu. Con số này mô tả kết quả trong tập tài liệu, còn giá trị dự báo tiến cứu cần bằng chứng riêng. (§§3.3–3.4, 4.1, 5)

**Phân loại và phạm vi.** Copernicus công bố bài dưới nhãn *Review*, ngày 19/08/2024, trong *Earth System Dynamics* 15(4), pp. 1117–1135. Nhóm tác giả tự tìm, mã hóa và phân tích tập công bố ở §3. Chứng cứ về từng hệ đến từ các công trình được tổng hợp. Fig. 1–2 minh họa cơ chế và cách đọc chỉ báo, còn Fig. 3–7 trình bày thống kê tài liệu. Hồ sơ dùng trang in 1117–1135, tương ứng PDF 1–19. Đã đọc toàn bộ PDF và đối chiếu chọn lọc Supplement §§S1–S3. Dữ liệu tổng quan do tác giả công bố nằm ở Supplement §S3. Bản bài báo và phụ lục được tra cứu chưa cho thấy kho mã dành riêng cho §3 hoặc correction chính thức. [Bản xuất bản](https://esd.copernicus.org/articles/15/1117/2024/) · [Supplement](https://doi.org/10.5194/esd-15-1117-2024-supplement)

## 02. Scientific Background and Motivation

Gilmore (1981) mô tả các dấu hiệu của catastrophic bifurcations. Wissel (1984) nối thời gian hồi phục với việc tiến tới ngưỡng trong sinh thái. Các nghiên cứu khí hậu và sinh thái đầu những năm 2000 đưa ý tưởng CSD vào phân tích chuỗi. Scheffer et al. (2009) hệ thống hóa những chỉ báo này và góp phần phổ biến thuật ngữ. Đến thời điểm bài công bố, quan trắc dài hạn, viễn thám và công cụ tính toán mở rộng cơ hội kiểm nghiệm. Các triển khai trước đó khác nhau về mục tiêu, chỉ báo, đối tượng và tiêu chuẩn thành công, nên cần một bản đồ ứng dụng liên ngành. (§§1, 3, 4, pp. 1118, 1122–1125)

Hai kết quả lý thuyết định hình câu hỏi của bài. Một số regime shifts có thể xảy ra mà thiếu dấu hiệu CSD có thể đo được. Một số chuyển đổi trơn và thuận nghịch vẫn thể hiện các xu hướng thường gán cho CSD. Vì vậy, câu hỏi thực nghiệm gồm cả khả năng quan sát tín hiệu và mức độ đặc hiệu của tín hiệu với tipping. (§§1, 4.2.2, Hastings & Wysham, 2010, Kéfi et al., 2013)

## 03. Review Methodology

| Nội dung | Cách bài thực hiện | Nguồn |
|---|---|---|
| Thiết kế | Tổng quan có tìm kiếm và sàng lọc tài liệu thực nghiệm, được tác giả mô tả là non-exhaustive. Phần lý thuyết chọn các phương pháp đại diện. | §§2–3 |
| Nguồn và chiến lược | Web of Science Topic Search trên title, abstract và keywords, 01/01/2004–01/04/2023. Kết hợp nhóm từ về tipping, catastrophic/regime/abrupt shifts và critical transitions với nhóm early warnings, warning signs, resilience/leading indicators và precursors. Chuỗi gốc và đường dẫn truy vấn nằm trong Supplement. | §3, pp. 1122–1123, Supplement §S1 |
| Phạm vi loại trừ | Tác giả loại cụm tìm kiếm về phase transitions để tránh mở rộng sang một mảng vật lý riêng. Bài báo cáo 3.916 kết quả nếu thêm cụm đó. Truy vấn bổ sung giai đoạn 1960 đến trước 2004 trả 11 công bố, trong đó tác giả xác định 1 liên quan bifurcation. | §3, p. 1123 |
| Sàng lọc | 887 công bố duy nhất được sàng lọc. Tác giả xác định 229 công bố có ít nhất một ứng dụng EWS trên dữ liệu thực nhằm báo hiệu một tipping point. Phần phương pháp ghi rằng tác giả loại các công bố trong năm 2023 khỏi tổng hợp, còn phạm vi gắn với con số 229 ở §3.1 và Fig. 3 có điểm lệch, xem §09. | §§3–3.1, Fig. 3 |
| Mã hóa | Domain, field, system, tipping point, nguồn và dạng dữ liệu, indicator, indicator type và performance theo bài gốc. Positive là nhận diện được dấu hiệu, negative là thiếu hoặc ngược dấu hiệu dự kiến, mixed là kết quả khác nhau giữa chỉ báo hoặc bộ dữ liệu, inconclusive là chưa đủ rõ để kết luận. SD và coefficient of variation được đưa về nhóm variance. | §§3, 3.4, Fig. 6, Supplement §§S1, S3 |
| Tổng hợp | Thống kê mô tả và alluvial plots trong R 4.3.1. Fig. 3 đếm theo năm, Fig. 4 và Fig. 6 hiển thị các tổ hợp phân loại, Fig. 5 và Fig. 7 tổng hợp tần suất/chất lượng báo cáo theo EWS. Quy tắc xử lý đầy đủ các tổ hợp nhiều nhãn hoặc trùng DOI khi dựng từng panel cần đối chiếu thêm. | §3, Figs. 3–7, Supplement §§S1–S3 |
| Chi tiết chưa báo cáo | `Not reported` cho protocol đăng ký, quy trình sàng lọc độc lập, xử lý bất đồng giữa người mã hóa, độ nhất quán giữa người mã hóa và đánh giá risk of bias theo từng công trình trong các phần đã kiểm tra. Bài không chuẩn hóa hypothesis tests hoặc effect sizes để gộp. | §§3, 4.1, Author contributions, Supplement §S1 |

Trong Supplement §S1, nhóm `survey` bao gồm field survey, hồ sơ theo dõi, dữ liệu khí hậu lịch sử và dữ liệu y tế như EEG, hồ sơ nhập viện hoặc dữ liệu phân tử. Nhãn `autocorrelation` cũng gộp một số thước đo tương quan và hệ số tự hồi quy. Do đó, các nhóm này phục vụ việc đếm mức độ sử dụng. Muốn so sánh estimator hoặc thiết kế mẫu, cần quay về định nghĩa của từng nghiên cứu. (§§3.2–3.3, Supplement §S1)

## 04. Theoretical Foundations

### Tipping, local stability và critical slowing down

Một **tipping point** đánh dấu ngưỡng dẫn tới thay đổi trạng thái nhanh so với thang thời gian nền, đôi khi khó đảo ngược. Bài dùng ba cơ chế quanh trạng thái cân bằng ổn định. Các phase transitions được nhắc như một lớp hiện tượng liên quan. Mẫu lý thuyết chủ đạo của EWS trong bài là saddle-node (fold). (§§1–2)

| Cơ chế | Điều gây chuyển trạng thái | Hàm ý cho EWS |
|---|---|---|
| **B-tipping** | Driver dịch qua bifurcation và trạng thái đang bám theo mất ổn định hoặc biến mất. | CSD có cơ sở rõ khi trạng thái tiến chậm qua một bifurcation có mode hồi phục yếu dần và observable ghi nhận được mode đó. |
| **N-tipping** | Một dao động ngẫu nhiên đưa quỹ đạo qua biên basin khi attractor vẫn tồn tại. | Với hệ đóng băng, một lần thoát do noise có thể thiếu tiền triệu CSD. Flickering hoặc thông tin về first-exit có thể hữu ích trong những cấu hình phù hợp hơn. |
| **R-tipping** | Input thay đổi đủ nhanh để quỹ đạo mất khả năng bám trạng thái hút thay đổi theo thời gian. | Bài dẫn ví dụ có EWS cho R-tipping. Động lực của quỹ đạo và rate của input chi phối khả năng chuyển giao các chỉ báo quen thuộc. |
| **B–N interaction** | Driver tiến về bifurcation, còn noise có thể đẩy hệ ra khỏi basin trước khi qua ngưỡng tất định. | Xu hướng CSD có thể đi cùng xác suất thoát tăng. Thời điểm thoát trên một quỹ đạo còn phụ thuộc realization của noise. |

Nguồn cho phân loại và hàm ý ở cấp bài là §§2–2.2, pp. 1118–1122. Bài nhắc transcritical, pitchfork và Hopf để giải thích vì sao EWS tương tự có thể xuất hiện quanh nhiều bifurcation. Dạng chuyển, ổn định và biên độ sau ngưỡng phụ thuộc normal form và cấu hình cụ thể. Khoảng cách đến biên basin và tốc độ hồi phục cục bộ là hai đại lượng khác nhau. (§§2, 4.2.2)

**Paper-reported.** Khi phản hồi phục hồi yếu đi, hệ trở về cân bằng chậm hơn sau một nhiễu loạn nhỏ. Fig. 1 minh họa hai độ cong của giếng thế. Fig. 2 cho thấy chuỗi đã detrend, các scatterplot `X(t)`–`X(t+1)` và AR(1) tính theo moving window. Điểm AR(1) được đặt ở cuối cửa sổ dùng để tính. Với dữ liệu thực, return rate trực tiếp đòi hỏi nhận diện được perturbation và trạng thái hồi phục tham chiếu. (§2.1, Figs. 1–2, pp. 1120–1121)

**AI-generated interpretation, khai triển định lượng của §2.1.** Với một mode hồi phục thực chi phối, tuyến tính hóa quanh trạng thái hút đóng băng cho $\dot{z}\simeq-\kappa z$, $\kappa>0$, nên thời gian e-folding là $\tau_r=1/\kappa$. Nếu trong một cửa sổ có thể xấp xỉ quá trình bằng Ornstein–Uhlenbeck với forcing trắng cộng tính $dz=-\kappa z\,dt+\sigma\,dW_t$, lấy mẫu đều mỗi $\Delta t$, thì trạng thái dừng cục bộ cho

$$
\rho(\Delta t)=e^{-\kappa\Delta t},
\qquad
\operatorname{Var}(z)=\frac{\sigma^2}{2\kappa}.
$$

Khi $\kappa\downarrow 0$, lag-1 autocorrelation tiến tới 1 trong mô hình này. Phương sai tăng nếu biên độ noise không đổi và phép đo phản ánh mode tới hạn. Các quan hệ dùng được khi drift đủ chậm so với hồi phục trong cửa sổ và dao động còn đủ nhỏ để tuyến tính hóa. Với hệ đa chiều, tốc độ suy giảm tuyến tính liên quan đến phần thực của trị riêng chi phối. Một mode dao động, quan sát chiếu yếu lên mode tới hạn, input có tương quan hoặc nhiễu đo thay đổi có thể làm cho AR(1) hay variance đi khác hướng. (§§2.1, 4.2.1, 4.2.3)

### Dấu hiệu ngoài CSD

Skewness có thể phản ánh độ bất đối xứng khi dao động lệch về trạng thái thay thế. Dấu của xu hướng phụ thuộc phía của trạng thái đó trên observable. Flickering là những lần chuyển tạm giữa các basin và có thể tăng variance hoặc tạo heteroscedasticity. Multimodality trong potential analysis gợi ý các trạng thái thường gặp. Mùa vụ hoặc forcing ngoài có thể tạo nhiều mode trong phân bố quan sát. Các phương pháp dựa trên patch, trait hoặc cấu trúc mạng cần giả định về quá trình sinh ra pattern tương ứng. Cùng một thống kê, chẳng hạn variance, có thể biểu hiện qua nhiều cơ chế. (§§2.2.1–2.2.7, Table 2)

## 05. Scientific Knowledge Synthesis

- **Mức độ sử dụng và độ đa dạng.** Sinh thái dẫn đầu và dùng nhiều nhóm chỉ báo nhất. Y tế đứng thứ hai theo §3.1, với một cụm nghiên cứu dùng dynamic network biomarkers. Dữ liệu thời gian chiếm ưu thế. Dữ liệu thuần không gian xuất hiện trong nhóm sinh thái ở cách phân loại của bài. Viễn thám mở rộng cả chuỗi thời gian lẫn phân tích pattern, đồng thời tạo vấn đề về tính nhất quán giữa cảm biến. (§§3.1–3.3, Figs. 3–5, Supplement Figs. S1–S4)
- **Kết quả hồi cứu thay đổi theo chỉ báo và bối cảnh.** Variance, autocorrelation, skewness và power spectrum có cả kết quả thuận và bất lợi. Fig. 7 cho thấy dynamic network biomarkers được mã hóa dương tính trong các lượt hiển thị. Các công trình sử dụng chỉ báo theo thiết kế riêng và có tiêu chí khác nhau, nên so sánh này mô tả corpus. §3.4 cũng nêu kurtosis là trường hợp nổi bật có nhiều kết quả mixed hoặc negative. (§§3.3–4.1, Figs. 5–7)
- **Forcing, noise và thiết bị đo có thể làm sai diễn giải.** CSD dễ quan sát hơn khi driver thay đổi chậm so với hồi phục và perturbations đủ nhỏ. Nhiễu màu, driver có xu hướng riêng và nhiều driver tác động đồng thời có thể làm các EWS bất đồng. Phân tích song song driver hữu ích khi driver đủ độc lập với biến hệ. Với hồi tiếp tái tuần hoàn ẩm ở Amazon, biến mưa cũng có thể tham gia động lực của hệ. Khi một chuỗi ghép nhiều cảm biến, SNR tăng theo thời gian có thể đẩy AR(1) lên đồng thời làm variance giảm. (§4.2.1, Dai et al., 2015, Smith et al., 2023)
- **Phát hiện thay đổi resilience, định cơ chế và dự báo là các đích khác nhau.** Một bản đồ resilience có thể xếp hạng các hệ tương tự tại cùng thời điểm. Dự báo sự kiện cần xác định biến cố tham chiếu, horizon và dữ liệu có tại thời điểm phát báo động. Với committed response, ngưỡng động lực có thể đã qua rất lâu trước khi chuyển đổi biểu hiện đầy đủ. CSD cũng có thể xuất hiện trước chuyển trơn, thuận nghịch. (§§4.1–4.2.2, 5)
- **Quan sát từng thành phần có thể bỏ lỡ tới hạn ở hệ liên kết.** Các biến khác nhau có thể cho xu hướng khác nhau nếu độ nhạy với mode tới hạn khác nhau. Với *two-phase cascade*, tipping ở hệ đầu có thể đưa hệ thứ hai gần ngưỡng và tạo bước nhảy EWS ở hệ thứ hai. Với *joint* hoặc *domino cascade*, diễn biến đồng thời hoặc nhanh khiến cảnh báo riêng từ hệ thứ hai khó quan sát. Các kiểu cascade ở đây đến từ mô hình và nghiên cứu được dẫn. (§§4.2.3–4.2.4)

**Số liệu theo nguồn.** §3.1 báo cáo tỷ lệ theo lĩnh vực là 43,6% sinh thái, 22,6% y tế, 14,6% khí hậu, 12% khoa học xã hội và 7,6% khoa học vật lý. Trong Fig. 4, nhóm nguồn lớn nhất là survey (106 lượt), sau đó là lab experiment (50), remote sensing (29), palaeo (26), field experiment (17) và social data (14). Supplement §S1 ghi variance ở 136 bài, autocorrelation ở 119 bài và skewness ở 38 bài theo nhóm chỉ báo đã mã hóa. Một bài có thể đóng góp cho nhiều chỉ báo. Fig. 6 ghi 179/239 lượt CSD-based (74,9%) và 60/239 lượt non-CSD-based (25,1%). Các tỷ lệ đó dùng số lượt phân loại trong hình. (§§3.1–3.3, Figs. 4–6, Supplement §S1)

## 06. Methodological Landscape

Taxonomy ở Table 2 dùng hai trục, cơ sở CSD và cách xây dựng chỉ báo theo pattern hoặc process model. ML xuất hiện ở cả nhánh CSD-based và non-CSD-based vì nhãn phụ thuộc dữ liệu học và đặc trưng đích. Một số phương pháp như likelihood với fold normal form trực tiếp đưa giả thuyết bifurcation vào model. Khả năng suy luận của chúng phụ thuộc cấu trúc các mô hình đem so sánh. (§§2.1–2.2, 4.3.3)

| Approach | Scientific purpose | Main assumptions | Strengths | Limitations | Primary reference |
|---|---|---|---|---|---|
| Return rate/time sau perturbation | Ước lượng hồi phục cục bộ | Perturbation và baseline xác định được, hệ xấp xỉ ổn định trong lúc hồi phục | Gần với cơ chế CSD | Khó tìm và đồng nhất perturbations trong lịch sử quan trắc | Wissel (1984), Veraart et al. (2012), §2.1 và §4.1 |
| Rolling AR(1), variance, spectral reddening, DFA | Theo dõi thay đổi độ nhớ, độ phân tán và phân bố công suất | Detrending phù hợp, cửa sổ đủ mẫu, noise và hệ đo được xét đến | Áp dụng được cho một chuỗi, dễ kiểm tra trực quan bằng nhiều chỉ báo | Nhạy với sampling, cửa sổ, forcing và cấu trúc noise | Scheffer et al. (2009), Dakos et al. (2012), §2.1, Fig. 2 |
| Spatial correlation/variance, patch metrics | Tìm tín hiệu trên trường không gian hoặc pattern tự tổ chức | So sánh cùng độ phân giải, kiểm soát dị thể và forcing không gian | Có thể dùng khi chuỗi thời gian ngắn | Tín hiệu phụ thuộc process tạo pattern, scale và độ đồng nhất dữ liệu | Guttal & Jayaprakash (2009), Dakos et al. (2010, 2011), §§2.1, 2.2.4 |
| Skewness, flickering, potential analysis | Tìm bất đối xứng, chuyển qua lại hoặc các mode phân bố | Sampling bao quát tail/basin, mùa vụ và trạng thái do forcing đã được xét | Phù hợp cho một số dao động lớn quanh nhiều trạng thái | Cùng dấu hiệu có thể đến từ nhiễu ngoại sinh hoặc trộn phân bố | Guttal & Jayaprakash (2008), Livina et al. (2010), Dakos et al. (2013), §§2.2.1–2.2.3 |
| Generalized model, time-varying AR | Ước lượng thay đổi ổn định hoặc tham số hồi phục | Cấu trúc cục bộ hữu ích và observables đủ thông tin | Có thể dùng hiểu biết về quá trình để ràng buộc ước lượng | Phụ thuộc giả định và khả năng nhận diện tham số | Lade & Gross (2012), Laitinen et al. (2021), §2.1, Table 2 |
| Likelihood fold so với baseline, threshold state-space AR, drift–diffusion–jump | So sánh giả thuyết có ngưỡng, ước lượng thay đổi drift/noise hoặc jump | Candidate models, observation noise và cấu trúc residual phù hợp | So sánh mô hình và đánh giá bất định trực tiếp | Kết luận phụ thuộc tập mô hình và cần đối chứng cơ chế | Boettiger & Hastings (2012b), Ives & Dakos (2012), §2.2.5, Table 2 |
| Network measures, PCA/EOF, trait hoặc function indicators | Định vị mode, liên kết hoặc biến chức năng có thông tin cảnh báo | Multivariate sampling đủ, metric đo được cấu trúc liên quan đến biến cố | Tận dụng nhiều kênh và hiểu biết về hệ | PCA ưu tiên phương sai, mạng tương quan phụ thuộc cả common drivers | Clements & Ozgul (2016), Weinans et al. (2019, 2021), Nowack et al. (2020), §§4.2.2–4.3.1 |
| Composite EWS và deep learning | Kết hợp đặc trưng, phân loại động lực tiền chuyển hoặc kiểu bifurcation trong các lớp đã học | Dữ liệu train đại diện, tập test độc lập, đủ đối chứng | Có thể tích hợp nhiều dạng thông tin | Domain shift và lựa chọn training set giới hạn khả năng tổng quát | Drake & Griffen (2010), Bury et al. (2021), Dylewsky et al. (2023), §§4.3.1, 4.3.3 |

**Công cụ ở Table 1.** `earlywarnings` (R) tính nhóm metric/model-based. `earlywarning` (R) fit mô hình có và không có saddle-node theo likelihood. `Generic_ews` là bản MATLAB kế thừa toolbox R. `spatialwarnings` (R) phục vụ dữ liệu không gian. `ewstools` (Python) có các bộ phân loại deep learning. `EWSmethods` (R) có chỉ báo đa biến. Đây là các công cụ được review liệt kê. Phần §3 chỉ báo phiên bản R và mô tả phân tích tổng hợp. (Table 1, p. 1119, §3)

## 07. Scientific Evidence and Citation Network

| Scientific claim | Supporting evidence | Primary reference | Evidence type | Source location in review |
|---|---|---|---|---|
| Tổng quan ghi nhận 229 công bố có ứng dụng EWS trên dữ liệu thực | Tìm kiếm, sàng lọc và mã hóa của nhóm review, với số đếm trực tiếp trên tập tài liệu | Dakos et al. (2024), nguồn trực tiếp | Paper-reported, literature synthesis | §3, Fig. 3, Supplement §§S1–S3 |
| Kết quả dương tính được báo cáo nhiều nhất | Fig. 6 ghi 162 positive, 59 mixed, 8 negative và 10 inconclusive. Tỷ lệ và đơn vị tổng hợp cần xem §09. | Dakos et al. (2024), nguồn trực tiếp | Paper-reported, descriptive synthesis | §3.4, Fig. 6, §4.1 |
| Return rate có thể suy giảm trước collapse trong hệ kiểm soát | Thí nghiệm sinh học cung cấp phép đo hồi phục dưới điều kiện thiết lập | Dai et al. (2012), Veraart et al. (2012), qua review | Secondary evidence, controlled experiment | §4.1, p. 1125 |
| Một chuyển đổi trơn vẫn có thể có EWS kiểu CSD | Mô hình và phân tích các trường hợp không catastrophic | Kéfi et al. (2013), đã đối chiếu nguồn trực tiếp | Secondary evidence, analytical/numerical | §§1, 4.2.2 |
| Hồi cứu có điều kiện theo sự kiện có thể làm tăng báo động giả | Mô phỏng quỹ đạo thoát ngẫu nhiên, nhóm chọn theo collapse và nhóm đối chiếu | Boettiger & Hastings (2012a), đã đối chiếu nguồn trực tiếp | Secondary evidence, numerical simulation | §§3.4, 4.1 |
| AR(1) và variance không nhất quán trước biến đổi phi tuyến trong nhiều chuỗi dài | Kiểm nghiệm trên chuỗi sinh thái thực cho kết quả phụ thuộc hệ và biến | Burthe et al. (2016), đã đối chiếu phần kết quả ở nguồn trực tiếp | Secondary evidence, observational/statistical inference | §4.2, Supplement Table S1 |
| Có thể thấy EWS trong một cấu hình R-tipping có noise | Với saddle-node có equilibrium drift và noise, variance và autocorrelation tăng có độ trễ so với lúc drift nhanh nhất. Tác giả tìm đường thoát có xác suất cao nhất bằng numerical continuation. | Ritchie & Sieber (2016), đã đối chiếu abstract của bản preprint cuối | Secondary evidence, analytical/numerical | §2, p. 1118 |
| Deep learning có thể vượt một số baseline thống kê trong các case studies được thử | Huấn luyện trên mô hình synthetic và thử trên các bộ dữ liệu mô phỏng/thực nghiệm chọn lọc | Bury et al. (2021), đã đối chiếu trực tiếp. Deb et al. (2022), qua review | Secondary evidence, computational validation | §4.3.3 |
| Tính phát hiện của cascade thay đổi theo liên kết và thời gian giữa các lần tipping | Mô hình phần tử liên kết và taxonomy cascade | Klose et al. (2020, 2021), qua review đối với kết quả mô hình | Secondary evidence, numerical/model synthesis | §4.2.4 |

Các dòng về corpus là **tổng hợp do tác giả review thực hiện**. Dữ liệu của từng hệ, hiệu năng trên từng ví dụ và bằng chứng cơ chế trong các nguồn dẫn là **secondary evidence** ở cấp bài review. Một DOI có thể xuất hiện trong nhiều bối cảnh ở Supplement Tables S1–S5. Đếm các dòng như quan sát độc lập có thể gán thêm trọng số cho cùng công trình. (§3, Supplement §S3)

## 08. Research Gaps and Open Problems

| Vấn đề | Tình trạng bằng chứng | Hướng tác giả đề xuất hoặc nêu cần kiểm tra |
|---|---|---|
| Chuyển từ hindsight sang cảnh báo có thể sử dụng | Nhiều proof-of-principle và phân tích hồi cứu. Chưa có chuẩn chung về test, threshold hay độ bất định. Selection và publication bias là các giải thích khả dĩ. | Kiểm nghiệm EWS trong bối cảnh phòng ngừa và quản lý, đồng thời xem xét cách kiểm định khác nhau giữa các bài. (§§4.1, 5) |
| Mức độ thay thế hoặc bổ sung giữa các EWS | Một số quan hệ giữa chỉ báo CSD đã có cơ sở toán. Quan hệ giữa nhiều chỉ báo generic và system-specific còn ít được kiểm tra có hệ thống. | So sánh các EWS trên nhiều hệ, xác định mức case-specific và xây dựng composite metrics. (§§4.2.2, 4.3.1) |
| Observable nào phản ánh mode tới hạn | Case studies đa biến cho thấy các biến có thể cho dấu hiệu khác nhau. PCA và cấu trúc mạng cần được kiểm tra theo quan sát và động lực cụ thể. | Kết hợp quan trắc đa chiều với phép chiếu hoặc chỉ báo network và đánh giá cách ghép bằng chứng. (§§4.2.3, 4.3.1) |
| Thiết bị và dữ liệu dài hạn | Dữ liệu viễn thám sẵn có hơn, nhưng chuỗi bị ảnh hưởng bởi lịch sử cảm biến và sản phẩm ghép. | Khai thác open datasets, tăng phân tích không gian và kiểm soát thay đổi acquisition/SNR. (§§4.2.1, 4.3.2) |
| ML với N-tipping và R-tipping | Một số kết quả thuận lợi ở bifurcation và phase transitions. Phạm vi training set hạn chế suy luận ngoài các kịch bản đã học. | Thử trên dữ liệu thực sẵn có và các kịch bản noise-/rate-tipping, xem xét kết hợp với thống kê cổ điển. (§4.3.3) |
| Committed response và cascade | Các minh họa cho thấy có thể cách xa giữa ngưỡng động lực và dấu hiệu quan sát, hoặc giữa EWS của hai hệ liên kết. | Tác giả để mở khả năng ứng xử của EWS trong committed response và nêu điều kiện khó quan sát cảnh báo trong joint/domino cascades. (§§4.2.1, 4.2.4) |

## 09. Critical Evaluation

**Authors' limitations.** Tìm kiếm một cơ sở dữ liệu với bộ từ khóa xác định có thể bỏ sót nghiên cứu. Nhiều ca là hệ đơn giản hoặc trong phòng thí nghiệm. Hindsight, publication bias, kiểm định không đồng nhất và khả năng chọn kết quả thuận lợi đều làm tăng nguy cơ sai lệch khi diễn giải phân bố performance. Các nhãn chỉ báo cũng gộp những phép đo và bối cảnh khác nhau. (§§3, 3.4, 4.1, Supplement §S1)

**AI-generated interpretation.** Taxonomy và các bảng dữ liệu giúp tìm công trình gốc theo cơ chế, observable và nguồn dữ liệu. Việc đối chiếu hiệu năng cần thêm thông tin về số trường hợp không có biến cố, horizon, mức báo động, thông tin sẵn có trước biến cố, tiêu chí thống kê và mức độc lập giữa các dòng có cùng DOI. So sánh các tỷ lệ giữa lĩnh vực cũng chịu ảnh hưởng của câu hỏi, quyền tiếp cận dữ liệu và tiêu chuẩn chọn bài. Có thể dùng danh mục công bố để chọn các hệ đưa vào benchmark. Ước lượng hiệu năng dự báo cần tập dữ liệu có cả ca chuyển và ca đối chứng. (§§3–4.1, Supplement §§S1–S3)

**AI-generated source audit.** Các đếm và tỷ lệ được giữ theo vị trí xuất hiện. Phép chia dưới đây dùng các số đếm in trong hình. Chưa có quy tắc đếm chi tiết hoặc script để hòa giải các chênh lệch.

| Điểm cần đối chiếu | Quan sát từ nguồn | Cách dùng trong hồ sơ |
|---|---|---|
| Phạm vi corpus 229 bài | §3 nêu truy vấn tới 01/04/2023 rồi loại năm 2023 khỏi tổng hợp. §3.1 nói 229 bài trong 2004–2023, còn caption Fig. 3 ghi 229 bài trong 2004–2022. Supplement Table S4 còn có DOI năm 2023, ví dụ `10.1016/j.ins.2023.01.076`. | Ghi riêng cửa sổ truy vấn và mốc của Fig. 3. Số DOI duy nhất dùng cho từng bảng/từng hình là `To verify`. |
| Đếm theo loại dữ liệu | Fig. 4 ghi 188 temporal, 20 spatial, 34 spatiotemporal, tổng 242 đơn vị trong hình. 188/242 cho 77,7%. Cột nguồn ghi 26 palaeo, tương đương khoảng 10,7% của 242, còn §3.2 nêu 10%. | Dùng mẫu số theo Fig. 4 khi đọc số đếm. Quy tắc chuyển từ tập công bố sang các tổ hợp flow là `To verify`. |
| Tỷ lệ performance | Fig. 6 ghi 162/239 positive (67,8%) và 59/239 mixed (24,7%). Từ hình, 8/239 negative xấp xỉ 3,35% và 10/239 inconclusive xấp xỉ 4,18%. §3.4 ghi 3,4% và 4,8% tương ứng, cộng bốn tỷ lệ văn bản được 100,7%. | Khi cần đầy đủ bốn nhóm, dùng số đếm trong hình và nêu số văn bản song song. Cách tính 4,8% và cách làm tròn tỷ lệ negative là `To verify`. |
| Negative trong social sciences | §3.4 nói không có kết quả negative cho social sciences. Fig. 6 cho thấy một nhánh negative màu xanh lá dẫn tới social sciences. Supplement Table S4 ghi ít nhất một dòng negative cho financial crisis (`10.1371/journal.pone.0144198`). Bài gốc này diễn giải riêng kết quả variance và bằng chứng CSD. | Giữ nhận định ở cấp trường hợp đối chiếu. Số tổng hợp negative của lĩnh vực và cách mã hóa là `To verify`. |
| Số EWS lặp lại và phạm vi DNB | §3.3 và Fig. 5 nêu 21 chỉ báo được dùng hơn một lần. Đếm các nhãn trong Fig. 7 và các hàng có tần suất lớn hơn 1 trong Supplement §S1 đều cho 25. §3.3 mô tả DNB chỉ có trong health, còn Table S4 xếp nghiên cứu temporal network sociomarkers của Li et al. (2023) vào `dynamic_network_biomarkers` ở social sciences. | Chưa xác định đủ quy tắc lọc cho từng hình hoặc liệu dòng Li et al. có được loại theo mốc năm. Lý do chênh lệch số chỉ báo là `To verify`. |

Nguồn đối chiếu cho bảng trên là bản hiển thị Figs. 3–7, văn bản §§3–3.4 và các phần đã đọc trong Supplement. [Bản xuất bản](https://esd.copernicus.org/articles/15/1117/2024/) · [Supplement](https://doi.org/10.5194/esd-15-1117-2024-supplement) · [Bài gốc về financial crisis](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0144198) · [Li et al. (2023)](https://www.sciencedirect.com/science/article/pii/S0020025523000762)

## 10. Scientific and Methodological Insights

- **Xác định đại lượng cần đo trước khi chọn EWS.** Return rate nhắm tới local stability, còn residence time, qua lại giữa basin và xác suất thoát nhắm tới các đặc trưng khác. Chọn mô hình và thống kê theo cơ chế giả thuyết, rồi đối chiếu các giải thích khác cùng tạo được pattern. (§§2, 4.2.1–4.2.2, AI-generated interpretation)
- **Kiểm tra quá trình quan sát song song với động lực.** Ghi thời điểm thay sensor, sampling interval, preprocessing, driver và quality flags. Kiểm tra AR(1) cùng variance và thay đổi quality/SNR. Khi có cấu trúc nhiều kênh, đối chiếu từng biến với phép chiếu đa biến và kiểm tra độ nhạy theo cách chọn kênh. (§§4.2.1, 4.2.3, AI-generated interpretation)
- **Tách thời điểm động lực, thời điểm quan sát và thời điểm báo động.** Có thể định nghĩa $t_*$ là thời điểm điều kiện ngưỡng được thỏa trong mô hình, $t_{\mathrm{event}}$ là onset theo tiêu chí quan sát và $t_{\mathrm{alarm}}$ là lúc chỉ báo vượt ngưỡng định trước. Lead time đối với sự kiện quan sát là $t_{\mathrm{event}}-t_{\mathrm{alarm}}$. Định nghĩa giúp so sánh kết quả khi có committed response hoặc bifurcation delay. (§§2, 4.2.1, 5, AI-generated interpretation)
- **Thu thập mọi lần chạy đủ điều kiện.** Nếu mục tiêu là dự báo, đưa chuỗi không chuyển và các giai đoạn ổn định vào đánh giá để đo báo động giả. Giữ chỉ báo đơn giản làm baseline cho composite EWS hoặc ML và kiểm tra giá trị tăng thêm trên cùng thiết kế dữ liệu. (§§4.1, 4.3.1, 4.3.3, AI-generated interpretation)

## 11. Relevance to My Research

**AI-generated interpretation, hướng ứng viên cho Nonlinear Time Series Analysis of Biomedical Signals.** Dùng framework của bài để thiết kế một benchmark nhỏ về *Mechanistic Modeling and Early-Warning Indicators of Physiological State Transitions*. Chọn một biến cố có định nghĩa theo dữ liệu và observable lấy mẫu đủ dày, chẳng hạn onset đã gán nhãn trên EEG, nếu có chuỗi nền dài và đủ phiên không biến cố. Bài có các ứng dụng y tế và EEG trong corpus. Từng mục tiêu sinh lý, cơ chế và khả năng triển khai vẫn cần đối chiếu với bài gốc, thiết kế dữ liệu và ngữ cảnh thực nghiệm cụ thể. (§§3.1–3.2, 4.2.2–4.2.3, Supplement Table S3)

**Đối chiếu trực tiếp hai nghiên cứu trong Supplement Table S3.** Wilkat et al. báo cáo thiếu bằng chứng CSD trước 105 cơn trên 28 người qua phép đánh giá với surrogate. Maturana et al. thấy variance và autocorrelation tăng từ hàng chục phút đến vài giờ trước cơn đầu chuỗi (*lead seizure*) ở 9/14 người trong phân tích của họ. Mốc onset, tiêu chí chọn cơn, thang thời gian và phép kiểm định cần được ghi riêng khi chuyển các phương pháp này sang benchmark. [Wilkat et al. (2019)](https://pubmed.ncbi.nlm.nih.gov/31575122/) · [Maturana et al. (2020)](https://www.nature.com/articles/s41467-020-15908-3)

| Câu hỏi ứng viên | Thiết kế và điều kiện cần kiểm tra |
|---|---|
| AR(1) và variance có phân biệt tiến gần mất ổn định với thay đổi input hoặc noise khi chỉ quan sát một phần hệ? | Mô phỏng bộ đối chứng có fold drift, noise-induced escape khi forcing cố định, mất tracking khi rate tăng và các chuỗi non-tipping với noise/SNR thay đổi. Thêm B–N khi có đủ lặp để so sánh phân bố thời điểm thoát. Ghi ground truth riêng cho bifurcation, basin crossing và observable onset. |
| Một EWS đa biến có thêm thông tin trên chỉ báo đơn kênh? | Dùng state-space observation model $y_t=h(x_t)+\eta_t$ và thay độ nhạy của kênh $h$ với mode tới hạn. So sánh AR(1)/variance từng kênh, PCA và composite nhỏ. Trên dữ liệu thực, cần timestamps đồng bộ, nhãn onset độc lập, ghi nhận nhiễu đo và nhiều cá thể hoặc phiên. |
| Cảnh báo có giá trị ở horizon cố định khi giả lập vận hành? | Dùng cửa sổ chỉ nhìn về quá khứ, quy tắc preprocessing có thể chạy tại thời điểm cảnh báo và ngưỡng xác định trong train. Chia test theo cá thể hoặc phiên độc lập, giữ các đoạn không biến cố. Báo sensitivity, false alarms trên đơn vị thời gian và phân bố lead time tại horizon định trước. |

Mô phỏng với ground truth kiểm tra được là phần khả thi trước. Bước thực nghiệm cần số biến cố đủ để đánh giá theo cá thể, độ dài baseline phù hợp với time scales, dữ liệu không biến cố và mốc sự kiện đáng tin cậy. Dữ liệu quan sát có thể kiểm tra khả năng cảnh báo và độ ổn định của dấu hiệu. Suy luận cơ chế sinh lý cần bằng chứng bổ sung về observable, input hoặc perturbation. (§§2.1, 4.1–4.2.3, căn cứ chuyển giao)

## 12. Literature Connections and Future Reading

| Reference | Giá trị cho lần đọc tiếp | Tình trạng trong phiên |
|---|---|---|
| Marten Scheffer et al. (2009), *Early-warning signals for critical transitions* | Nền tảng liên hệ CSD, variance, autocorrelation và các ví dụ đa hệ. | Đối chiếu nguồn publisher chọn lọc. [Nature](https://www.nature.com/articles/nature08227) |
| Peter Ashwin, Sebastian Wieczorek, Renato Vitolo và Peter Cox (2012), *Tipping points in open systems: bifurcation, noise-induced and rate-dependent examples in the climate system* | Phân biệt B/N/R theo động lực. Dakos et al. ghi năm 2011, cũng là năm bản arXiv xuất hiện. Ấn bản tạp chí thuộc năm 2012. | Đối chiếu metadata và abstract của cả hai phiên bản. [Ấn bản tạp chí](https://pubmed.ncbi.nlm.nih.gov/22291228/) · [Preprint](https://arxiv.org/abs/1103.0169) |
| Carl Boettiger và Alan Hastings (2012), *Quantifying limits to detection of early warning for critical transitions* | Likelihood và trade-off false-positive/false-negative khi đánh giá EWS. | Tham chiếu của review và hồ sơ có sẵn, chưa đọc lại full text trong phiên. [DOI](https://doi.org/10.1098/rsif.2012.0125) |
| Carl Boettiger và Alan Hastings (2012), *Early warning signals and the prosecutor’s fallacy* | Thiết kế đối chứng để hiểu bias khi chỉ chọn những quỹ đạo đã chuyển. | Đã đối chiếu trực tiếp phương pháp và diễn giải mô phỏng. [Full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC3497104/) |
| Sonia Kéfi, Vasilis Dakos, Marten Scheffer, Egbert H. van Nes và Max Rietkerk (2013), *Early warning signals also precede non-catastrophic transitions* | Kiểm tra độ đặc hiệu cho abrupt/catastrophic tipping bằng các chuyển đổi trơn. | Đã đối chiếu phần tổng quan của bản bài gốc. [Bản bài báo](https://sciences.ucf.edu/biology/d4lab/wp-content/uploads/sites/23/2024/08/Kefi-etal-2013.pdf) |
| Sarah J. Burthe et al. (2016), *Do early warning indicators consistently predict nonlinear change in long-term ecological data?* | Bằng chứng quan sát đối chiếu trực tiếp với các proof-of-principle. | Đã đối chiếu phần kết quả từ publisher. [Journal of Applied Ecology](https://besjournals.onlinelibrary.wiley.com/doi/10.1111/1365-2664.12519) |
| Paul Ritchie và Jan Sieber (2016), *Early-warning indicators for rate-induced tipping* | Làm rõ khi nào transient và noise tạo dấu hiệu có thể đo trước R-tipping. | Đã đối chiếu abstract và preprint. [Ấn bản tạp chí](https://doi.org/10.1063/1.4963012) · [Preprint](https://arxiv.org/abs/1509.01696) |
| Els Weinans, Rick Quax, Egbert H. van Nes và Ingrid A. van de Leemput (2021), *Evaluating the performance of multivariate indicators of resilience loss* | So sánh EWS đa biến để chọn baseline cho dữ liệu nhiều kênh. | Đối chiếu metadata và abstract ở kho trường. [Wageningen University & Research](https://research.wur.nl/en/publications/evaluating-the-performance-of-multivariate-indicators-of-resilien/) |
| Thomas M. Bury et al. (2021), *Deep learning for early warning signals of tipping points* | Normal forms synthetic, đánh giá trên các hệ ngoài train và điều kiện tổng quát hóa. Title của nguồn trực tiếp khác title trong References của review. | Đã đối chiếu trực tiếp mục tiêu, thiết kế và thảo luận. [PNAS full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC8488604/) |
| Liu L., Shao Z., Lv J., Xu F., Ren S., Jin Q., Yang J., Ma W., Xie H., Zhang D. và Chen X. (2020), *Identification of Early Warning Signals at the Critical Transition Point of Colorectal Cancer Based on Dynamic Network Analysis* | Ví dụ y sinh để kiểm tra định nghĩa biến cố, mục tiêu mà DNB ước lượng và cấu trúc dữ liệu đo. | Đối chiếu metadata và các đoạn chọn lọc ở nguồn trực tiếp. [Frontiers](https://www.frontiersin.org/journals/bioengineering-and-biotechnology/articles/10.3389/fbioe.2020.00530/full) |
| Theresa Wilkat, Thorsten Rings và Klaus Lehnertz (2019), *No evidence for critical slowing down prior to human epileptic seizures* | Surrogate tests và kiểm tra sensitivity/specificity với dữ liệu nhiều kênh dài hạn. | Đối chiếu metadata và abstract. [PubMed](https://pubmed.ncbi.nlm.nih.gov/31575122/) |
| Matias I. Maturana et al. (2020), *Critical slowing down as a biomarker for seizure susceptibility* | Định nghĩa lead seizure và phân tích chỉ báo theo nhiều thang thời gian. | Đối chiếu các phần kết quả chọn lọc từ publisher. [Nature Communications](https://www.nature.com/articles/s41467-020-15908-3) |

## 13. Systematic Data Extraction

| Extraction field | Extracted information | Source location |
|---|---|---|
| Article type | `review`, bản đồ tài liệu thực nghiệm và tổng quan phương pháp | Abstract, §§2–4, publisher |
| Study design | Web of Science topic search, sàng lọc ứng dụng thực nghiệm, mã hóa công bố và thống kê mô tả | §3, Supplement §S1 |
| Research problem | Các EWS được ứng dụng ra sao và kết quả được báo cáo thế nào trên dữ liệu thực? | Abstract, §1 |
| Research objectives | Hệ thống hóa chỉ báo, phạm vi áp dụng, nguồn/dạng dữ liệu, performance và giới hạn | §§1–4 |
| Application domain | Ecology, health, climate, social sciences và physical sciences | §3.1, Fig. 3 |
| Investigated phenomenon | Tipping, regime shifts, CSD/resilience loss, flickering và cascade | §§1–2, 4.2 |
| Tipping mechanism | B-, N-, R-tipping và B–N interaction ở cấp lý thuyết. Nhiều biến cố thực nghiệm chưa được nhận dạng thống nhất | §§2–3, Supplement §S3 |
| Mechanism identification status | Các nguồn gốc có mức bằng chứng khác nhau. `Not reported` cho một thủ tục kiểm tra cơ chế thống nhất ở cấp corpus. | §§2–3, 4.1 |
| Theoretical framework | Local stability, basin escape, rate-dependent tracking, CSD và taxonomy CSD/non-CSD và pattern/process-based | §2, Table 2 |
| Dynamical model | Review trình bày fold normal form, generalized models, các họ AR và drift–diffusion–jump. | §§2.1–2.2, Table 2 |
| Model origin | Khung tổng hợp từ tài liệu nền và các phương pháp được dẫn | Table 2, §§2.1–2.2 |
| Model modifications | `Not applicable` cho thiết kế tổng quan. Bài trình bày phân loại và chỉ báo ở cấp tài liệu. | §§2–3 |
| State variables | Thay đổi theo hệ. Ví dụ gồm trạng thái sinh thái, khí hậu, sức khỏe và động lực xã hội. | §§2–3, Supplement Tables S1–S5 |
| Observable variables | Temporal/spatial/spatiotemporal. Ví dụ SST, VOD, chỉ số thực vật, EEG, dữ liệu hospitalisation hoặc phân tử. | §§3.2, 4.3.2, Supplement §S1 |
| Attractor type | Chủ yếu stable fixed equilibria trong nền tảng lý thuyết. Cấu trúc thực tế phụ thuộc từng hệ. | §§2–2.2 |
| Control parameters | Thay đổi theo nghiên cứu. Khái niệm gồm giá trị driver tại bifurcation và rate của input. | §§2, 4.2.1 |
| External forcing | Driver chậm, driver nhanh và nhiều driver được thảo luận. | §§2, 4.2.1 |
| Stochastic noise | Dao động nhỏ có thể làm lộ CSD. Noise mạnh có thể gây thoát basin. Nhiễu ngoại sinh và measurement noise/SNR ảnh hưởng EWS. | §§2–2.2, 4.2.1 |
| Transition definition | Ngưỡng dẫn tới chuyển nhanh và đôi khi khó đảo ngược. Sự kiện được mã hóa theo công trình. | §§1, 3, Supplement §S3 |
| Transition criterion | `Not reported` cho criterion chung của corpus. Từng nghiên cứu xác định theo hệ và lựa chọn dữ liệu. | §§3, 4.1, Supplement §S3 |
| Analysis methodology | Search, screening, regrouping, mô tả theo nhóm, alluvial plots trong R 4.3.1. | §3, Figs. 3–7 |
| EWS / Predictors | AR(1)/autocorrelation, variance, skewness và các chỉ báo recovery, spectral, spatial, network, trait hoặc model-based. | §§2.1–2.2, 3.3, Table 2, Supplement §S1 |
| Validation strategy | Tác giả mã hóa performance do công trình gốc báo cáo. Các thiết kế gốc trải từ laboratory proof-of-principle đến quan sát hồi cứu. | §§3–3.4, 4.1 |
| Evidence type | Literature synthesis với tần suất mô tả. Lý thuyết, mô phỏng, thí nghiệm có kiểm soát và nghiên cứu quan sát được dẫn. | §§2–4, §07 của hồ sơ |
| Evidence origin | Secondary ở cấp cơ chế và hiệu năng trên từng hệ. Nhóm review trực tiếp mã hóa và thống kê tập tài liệu. | §3, Author contributions, Supplement §S3 |
| Main scientific findings | Variance và autocorrelation phổ biến, dữ liệu thời gian chiếm ưu thế, báo cáo positive thường gặp và phụ thuộc thiết kế. | §§3.2–4.1, Figs. 4–7 |
| Main quantitative results | 887 công bố được sàng lọc, 229 được xác định thuộc corpus. Bài nêu 65 nhóm EWS. Fig. 4 có 188 lượt temporal trên tổng 242 trong hình. Fig. 6 có 162/239 positive (67,8%). Các điểm lệch về năm, tỷ lệ và số EWS lặp lại được ghi tại §09 của hồ sơ. | §§3–3.4, Figs. 3–7, Supplement §S1 |
| Authors' limitations | Tìm kiếm non-exhaustive, thiên lệch hindsight/publication, kiểm định heterogeneity, nhiễu và giới hạn quan trắc. | §§3, 4.1–4.2 |
| Alternative explanations | Chuyển trơn, biến đổi driver, nhiều driver hoặc SNR thay đổi có thể sinh tín hiệu tương tự. Các biến có độ nhạy khác nhau. | §§4.2.1–4.2.3 |
| Author-identified research gaps | Thử nghiệm EWS hướng tới phòng ngừa, phối hợp chỉ báo, quan sát đa biến và kiểm tra ML với N/R-tipping. | §§4.2.3, 4.3, 5 |
| Code availability | `Not reported` cho script tạo Figs. 3–7 ở các nguồn kiểm tra. Table 1 liệt kê các package EWS. | §3, Table 1, Data availability, Supplement §S1 |
| Data availability | Dữ liệu tổng quan được dẫn tới Supplement §S3, Tables S1–S5, có DOI công trình gốc. | Data availability, p. 1130, Supplement §S3 |
| Reproduction status | Chưa tái lập truy vấn, bảng mã hóa hay phép gộp hình. Đã kiểm tra số in trong hình và đối chiếu chọn lọc với phụ lục. | Figs. 3–7, Supplement §§S1–S3, §09 của hồ sơ |
| Research relevance | Nền tảng chọn observable, đối chứng cơ chế và đánh giá phát hiện/dự báo EWS. Liên hệ y sinh ở §11 của hồ sơ. | §§2, 4.2–5 |

## 14. Personal Research Notes

Awaiting personal research notes.

## Revision History

- **2026-12-13** — Tạo hồ sơ từ PDF xuất bản. Đối chiếu metadata Copernicus, Figs. 1–7, Tables 1–2, các phần liên quan của Supplement và một số nguồn gốc. Ghi các chênh lệch về phạm vi năm, số đếm và nhãn performance ở §09.
