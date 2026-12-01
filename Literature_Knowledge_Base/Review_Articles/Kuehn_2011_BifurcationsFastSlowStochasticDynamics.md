---
schema_version: "1.0"

paper_id: Kuehn_2011_BifurcationsFastSlowStochasticDynamics
title: "A mathematical framework for critical transitions: Bifurcations, fast–slow systems and stochastic dynamics"
authors:
  - Christian Kuehn
year: 2011
journal: "Physica D: Nonlinear Phenomena"
volume: "240"
issue: "12"
pages: "1020–1035"
doi: "10.1016/j.physd.2011.02.012"
url: "https://www.sciencedirect.com/science/article/pii/S0167278911000443"
pdf_path: "paper/1 A mathematical framework for critical transitions: Bifurcations, fast–slow systems and stochastic dynamics.pdf"

publisher_article_type: Research article
article_type: hybrid
article_subtypes: [narrative-review, theoretical, computational]
classification_reason: "Bài lấy tổng quan công cụ toán học cho critical transitions làm mục tiêu chính (Abstract, §§1, 10), đồng thời đề xuất định nghĩa và chứng minh các trường hợp normal form (§2), tính phương sai và thực hiện mô phỏng riêng (§§6–9). Hướng tổng quan dẫn dắt việc xếp hồ sơ vào Review_Articles."
classification_confidence: high

research_group: methodological
research_topics: [critical-transitions, tipping-theory, nonlinear-dynamics, mechanistic-modeling, dynamical-characterization, early-warning-signals, prediction]
application_domains: [ecology, climate-dynamics, medicine, finance]
phenomena: [loss-of-normal-hyperbolicity, critical-slowing-down, bifurcation-delay, stochastic-escape, noise-induced-oscillations]
tipping_mechanisms: [B-tipping, N-tipping, B-N-interaction]
theoretical_concepts: [geometric-singular-perturbation-theory, critical-manifold, slow-manifold, recovery-exponent, stochastic-bifurcation, large-deviations, first-exit]
dynamical_models: [fold, subcritical-Hopf, subcritical-pitchfork, transcritical, Ornstein-Uhlenbeck, stochastic-van-der-Pol]
research_methods: [narrative-synthesis, normal-form-analysis, stability-analysis, Fokker-Planck, sample-path-simulation, rolling-variance, lagged-autocorrelation]

evidence_types: [literature-synthesis, mathematical-proof, analytical-result, numerical-simulation]
evidence_origin: [original, secondary]

reading_status: unknown
reading_depth: unknown
note_status: source-checked
source_review_scope: "Đọc toàn bộ PDF bản xuất bản (16 trang), Abstract, §§1–10, Acknowledgements, References [1]–[91], đối chiếu bản hiển thị Figs. 1–14 và công thức trọng yếu. Kiểm tra metadata publisher và một số đoạn tương ứng trong arXiv v2. Bản xuất bản không có bảng hay phụ lục. Full text các reference khác chưa rà soát hệ thống. Chưa tái lập mô phỏng."
human_verified: false

date_first_read: null
date_reviewed: "2026-12-01"
last_updated: "2026-12-01"

discovery_source: null
inclusion_reason: "Nghiên cứu nền tảng nối hình học fast–slow, B-tipping và stochastic escape với điều kiện xuất hiện và giới hạn của early-warning signals."

code_url: null
data_url: null
supplementary_materials: []
correction_or_erratum: null

tags: [fast-slow, normal-forms, dynamic-bifurcation, stochastic-dynamics, variance, autocorrelation]
---

# Kuehn (2011) — A mathematical framework for critical transitions: Bifurcations, fast–slow systems and stochastic dynamics

## 01. Research Overview

Bài dùng **fast–slow dynamics** để giải thích vì sao một hệ đang biến đổi từ từ có thể rời nhanh trạng thái nó đang bám theo. Trong mô hình tất định, điểm bifurcation của hệ nhanh cho một mốc tham chiếu. Với tốc độ drift hữu hạn, quỹ đạo có thể rời trạng thái sau mốc đó do **bifurcation delay**. Nhiễu đủ mạnh so với mức phân tách thang thời gian có thể làm quỹ đạo thoát sớm. Bài phân tích variance và autocorrelation để hỏi observable nào phản ánh sự suy yếu của ổn định cục bộ, và observable nào còn bị chi phối bởi cách đo hoặc quy tắc chọn sample paths. (§§2–9)

**Phân loại.** Elsevier gắn nhãn *Research article*. Hồ sơ dùng `hybrid`, với tổng quan toán học là đóng góp dẫn dắt theo Abstract, §1 và §10. Phần original evidence gồm định nghĩa dựa trên candidate trajectory, các chứng minh phân loại normal forms theo định nghĩa đó, tính stationary moments dưới điều kiện biên phản xạ và các so sánh số hoặc hình học. Các định lý Fenichel, kết quả cổ điển về delay, pathwise concentration, Arnold–Boxler D-bifurcation và scaling của stochastic escape được trình bày lại từ tài liệu nền. [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0167278911000443)

**Phiên bản và phạm vi.** Bản dùng để trích xuất là PDF xuất bản, online từ 01/03/2011 và thuộc số ngày 01/06/2011. Số trang trong hồ sơ là trang in 1020–1035, ứng với PDF 1–16. Đã đọc §§1–10, Figs. 1–14, Acknowledgements và References. Bài gồm 14 hình, không có bảng hay phụ lục. Bản arXiv v2 được kiểm tra cục bộ ở các đoạn có sai biệt nội tại. Chưa tìm thấy correction chính thức, code, dữ liệu mô phỏng hoặc supplementary materials qua bản in, mục metadata được lập chỉ mục của ScienceDirect và tra cứu theo DOI. Các điểm cần kiểm tra lại trước khi dùng công thức nằm ở §09 của hồ sơ. [Metadata của số tạp chí](https://www.sciencedirect.com/science/article/abs/pii/S0167278911000443) · [arXiv:1101.2899v2](https://arxiv.org/abs/1101.2899v2)

## 02. Scientific Background and Motivation

Đến 2011, các nghiên cứu ứng dụng đã nêu bốn đặc trưng thường gặp của tipping: biến đổi định tính đột ngột, diễn ra nhanh so với động lực thường nhật, xảy ra gần ngưỡng và có thể đưa hệ đi xa trạng thái cũ. Các dấu hiệu được thảo luận gồm hồi phục chậm, variance tăng, bất đối xứng của dao động và autocorrelation tăng. Kuehn xem bài là phần bổ sung toán học cho Scheffer et al. [1], lấy bifurcation theory, stochastic multiscale analysis và các normal forms làm điểm bắt đầu. Ví dụ hệ sinh thái, khí hậu, hen, động kinh và thị trường tài chính có chức năng đặt vấn đề. (§1, pp. 1020–1021, Refs. [1]–[19])

Câu hỏi còn mở khi đó là khi nào một local bifurcation tạo ra đoạn chuyển động nhanh, thời điểm rời nhánh phụ thuộc vào drift và noise ra sao, và các xu hướng thống kê thay đổi thế nào theo cơ chế. Các normal forms cho phép đặt những câu hỏi này khi đã biết chính xác cấu trúc của mô hình và vị trí bifurcation. (§1, p. 1021, §§2–3, 6–10)

## 03. Review Methodology

| Nội dung | Cách bài thực hiện | Nguồn |
|---|---|---|
| Kiểu tổng quan | Narrative và tutorial synthesis theo công cụ toán học, đi từ deterministic ODE đến stochastic fast–slow dynamics. | Abstract, §§1, 10 |
| Phạm vi | Local equilibrium bifurcations, slow drift, dynamic delay, SDE, pathwise analysis, Fokker–Planck và random dynamical systems. | §§2–6 |
| Cách lựa chọn ví dụ | Tập trung vào các normal forms có thể phân tích rõ. Fold và Hopf là hai bifurcation generic của cân bằng theo một tham số. Pitchfork và transcritical được xét khi cấu trúc phương trình cho phép. Phân tích số EWS chủ yếu dùng ba mô hình có một biến nhanh. | §2, pp. 1023–1025, §§7–10 |
| Search strategy, cơ sở dữ liệu, khoảng thời gian, tiêu chí sàng lọc và đánh giá tài liệu | `Not reported`. References được dẫn theo từng nền tảng toán học và ví dụ. | §§1–10, References |
| Phần nghiên cứu nguyên gốc | Xây dựng tiêu chí hình học trong singular limit, kiểm tra bằng normal form, đưa noise vào biến nhanh, đối chiếu stationary density với ensemble và rolling statistics. | Def. 2.4, Props. 2.5–2.10, §§7–9 |

## 04. Theoretical Foundations

### Hình học fast–slow và điều kiện tới hạn

Gọi $x$ là biến nhanh và $y$ là biến chậm. Với $0<\epsilon\ll1$, dấu phẩy là đạo hàm theo fast time $t$ và dấu chấm là đạo hàm theo slow time $\tau=\epsilon t$,

$$
x'=f(x,y),\qquad y'=\epsilon g(x,y)
\quad\Longleftrightarrow\quad
\epsilon\dot x=f(x,y),\qquad \dot y=g(x,y).
$$

Tại $\epsilon=0$, **layer problem** đóng băng $y$ và giữ dòng nhanh $x'=f(x,y)$. **Reduced problem** giữ dòng chậm $\dot y=g(x,y)$ trên critical set $C=\{f(x,y)=0\}$. Normal hyperbolicity tại một điểm đòi hỏi mọi eigenvalues của $D_x f$ có phần thực khác 0. Nếu tất cả có phần thực âm, nhánh tương ứng là attracting. Trên một phần compact, normally hyperbolic của $C$, định lý Fenichel cho slow manifold $S_\epsilon$ locally invariant, cách nhánh gốc $O(\epsilon)$ theo Hausdorff distance. Kết luận này áp dụng trên phần nhánh đáp ứng giả định của định lý. (Eqs. (1)–(6), Thms. 2.1–2.2, pp. 1021–1022, Refs. [21], [24]–[27])

**Def. 2.4.** Một candidate là đường có hướng ghép từ các đoạn slow flow và fast flow. Điểm $p\in C$ mất normal hyperbolicity và là critical transition nếu tồn tại candidate có đoạn slow ngay trước $p$ nằm trên nhánh normally hyperbolic attracting, hướng về $p$, rồi chuyển sang đoạn fast tại $p$. Với lớp normal forms được xét, $y=0$ là bifurcation của hệ nhanh và $g\equiv1$ gần gốc. Hướng tiếp cận này còn có thể dùng với $g$ dương và cách 0 trong lân cận. Mệnh đề là điều kiện tồn tại một candidate. Với transcritical, outcome thực tế vẫn phụ thuộc nhánh, điều kiện khởi đầu và hướng rời. (§2, pp. 1023–1024, Def. 2.4, Props. 2.5–2.8)

| Fast subsystem | Nhánh hút ở $y<0$ và leading eigenvalue | Kết luận theo Def. 2.4 | Nguồn |
|---|---|---|---|
| Fold, $x'=-y-x^2$ | $x_*=\sqrt{-y}$, $\lambda=-2\sqrt{-y}$. Nhánh đẩy $x=-\sqrt{-y}$. | Tại fold generic, nhánh hút kết thúc và có candidate rời nhanh theo hướng $x<0$. | Eq. (7), Prop. 2.5, Fig. 3(a) |
| Hopf, $r'=yr+l_1r^3$, $\theta'=1$ | $x_*=0$, $\lambda_{1,2}=y\pm i$. | Subcritical $l_1>0$ có fast spiral đi ra ở $y=0$. Supercritical $l_1<0$ có stable small-amplitude cycles ở $y>0$ và không thỏa tiêu chí này. | Eq. (8), Prop. 2.6, Fig. 3(b) |
| Pitchfork, $x'=yx+\alpha x^3$ | $x_*=0$, $\lambda=y$. Với $\alpha>0$, hai nhánh đẩy là $x=\pm\sqrt{-y/\alpha}$. | Subcritical $\alpha>0$ thỏa tiêu chí. Supercritical $\alpha<0$ có hai nhánh hút mọc liên tục ở $y>0$. | Prop. 2.7, Fig. 3(c) |
| Transcritical, $x'=yx-x^2$ | $x_*=0$, $\lambda=y$. Nhánh còn lại $x=y$ hút khi $y>0$. | Hai nhánh trao đổi ổn định. Candidate trên $x=0,\ y<0$ có thể nối với đoạn $x<0$ khi $y=0$. | Prop. 2.8, Fig. 3(d) |

Recovery exponent trong Def. 2.9 đo bậc suy giảm của $|\operatorname{Re}\lambda_{\rm lead}(y)|$ khi $y\uparrow0$. Prop. 2.10 cho bậc $1/2$ ở fold và $1$ ở Hopf, pitchfork, transcritical. Phép tuyến tính hóa trả lời tốc độ phục hồi của nhiễu loạn nhỏ quanh trạng thái hút đóng băng. Def. 3.1 dùng infimum và supremum của khoảng cách từ $p$ đến các $\omega$-limits có thể đạt bằng đoạn nhanh. Với transcritical, bài nêu $l_i=0$ và $l_s=\infty$. Hướng rời trong local normal form cung cấp thông tin về chuyển động gần $p$. Muốn xác định đích hữu hạn cần biết động lực toàn cục. (Eq. (9), Def. 2.9, Prop. 2.10, Def. 3.1, pp. 1024–1025)

### Hệ ngẫu nhiên và chỉ báo cục bộ

Với additive Brownian noise chỉ trên biến nhanh và $g=1$, dạng dùng ở §§7–9 là $dx_t=f(x_t,y_t)\,dt+\sigma\,dW_t$, $dy_t=\epsilon\,dt$. Trên slow time, drift và diffusion của phương trình $x$ lần lượt mang hệ số $1/\epsilon$ và $1/\sqrt\epsilon$. Ở xa vùng mất normal hyperbolicity, tọa độ lệch $\xi=x-h_\epsilon(y)$ có thể được xấp xỉ tuyến tính. OU baseline, Eq. (22), có stationary variance $\sigma^2/(2a)$ với $a>0$ là độ lớn của hệ số hồi phục và được xem là $O(1)$. Ký hiệu $a$ ở đây tương ứng với $\alpha$ trong Eq. (22). Theorem 4.1 tóm tắt estimate của Berglund–Gentz về xác suất ở lại trong neighborhood có bề rộng phụ thuộc variance quanh attracting slow manifold. (§4, Eqs. (16)–(25), Ref. [32])

**AI-generated interpretation.** Với frozen scalar OU trong fast time, đặt $a(y)=-\partial_x f(x_*(y),y)>0$. Khi đã bỏ transient, phương sai là $\sigma^2/(2a)$ và correlation tại lag thời gian $\Delta t$ là $e^{-a\Delta t}$. Hai công thức giải thích vì sao variance và autocorrelation có thể cùng tăng khi $a\downarrow0$. Chúng đòi hỏi local stationarity, noise biên độ gần cố định và quan sát được mode hồi phục. Suy ra luật OU cục bộ $\operatorname{Var}\propto(-y)^{-1/2}$ cho fold và $\operatorname{Var}\propto(-y)^{-1}$ cho hai normal forms scalar còn lại trong miền hợp lệ. Sát ngưỡng, nonlinear dynamics, finite drift và escape làm thay đổi các quan hệ này. (Suy ra từ Prop. 2.10 và Eqs. (22)–(24), đối chiếu §§7–9)

## 05. Scientific Knowledge Synthesis

### Bifurcation, drift hữu hạn và noise-induced escape

- **B-tipping.** Định nghĩa và normal forms đặt mốc hình học tại $y=0$ khi drift dẫn hệ tới đó. Với $\epsilon>0$, khoảng cách theo $y$ đến mặt cắt thoát của fold là $O(\epsilon^{2/3})$ và map giữa hai mặt cắt có contraction $O(e^{-K/\epsilon})$. Với Hopf, tích lũy contraction trước bifurcation có thể bù expansion sau bifurcation, khiến quỹ đạo bám nhánh đã đẩy một thời gian. Eq. (11) dùng cân bằng phần thực của tích phân eigenvalue trên slow time để xấp xỉ way-in/way-out map, dưới các giả định kỹ thuật nêu trong §3. Đây là các kết quả được bài dẫn lại. (Thms. 3.2–3.3, Figs. 2, 4, Refs. [37]–[42])
- **N-tipping và cạnh tranh giữa B và N.** Ở frozen fold của Eq. (35), cân bằng hút $x=\sqrt y$ và cân bằng đẩy $x=-\sqrt y$ cùng tồn tại khi $y>0$. Với $U=-yx+x^3/3$, độ cao rào thế là $H=U(-\sqrt y)-U(\sqrt y)=4y^{3/2}/3$. Time-to-escape có thang mũ $e^{2H/\sigma^2}$ trong xấp xỉ large deviations. Khi drift hướng **về** fold, kết quả tổng thuật ở Thm. 6.1 đặt hai chế độ $\sigma\ll\sqrt\epsilon$ và $\sigma\gg\sqrt\epsilon$ tương ứng với xác suất thoát trước fold rất thấp và rất cao. Eq. (37) nêu $\sigma\approx\epsilon^{3/4}$ như scaling trung gian được gợi ý cho transcritical và pitchfork. Các vấn đề về dấu trong bản in được ghi tại §09. (§6, pp. 1029–1030, Ref. [32])
- **Ví dụ có slow feedback.** Stochastic van der Pol có $f=y-x^3/3+x$ và $g=a-x$. Với $a=1.05$, hệ tất định hội tụ về cân bằng gần fold $x=1$. Quỹ đạo có noise trong Fig. 8 rời khu vực đó và có dạng relaxation oscillations. Đây là minh họa của noise-induced dynamics khi slow variable là nội sinh. (§6, Eq. (38), Fig. 8)
- **Phạm vi R-tipping.** Các phân tích drift hữu hạn ở §3 đi qua bifurcation của hệ nhanh. Cơ chế rate-induced loss of tracking khi frozen attractor vẫn tồn tại và ổn định nằm ngoài thiết kế của bài. Nhãn B/N trong hồ sơ là cách diễn giải theo taxonomy về sau, dựa trên hình học và noise của mô hình. [Ashwin et al. (2012)](https://pubmed.ncbi.nlm.nih.gov/22291228/)

### Hai loại stochastic bifurcation

**D-bifurcation** liên quan đến sự xuất hiện của họ invariant measures khác trong random dynamical system và sự hội tụ yếu của họ đó về measure tham chiếu. **P-bifurcation** mô tả đổi hình dạng của stationary density. Trong ví dụ Arnold–Boxler, Eq. (28) có drift $yx-x^2$ và multiplicative Stratonovich noise $\sigma x\circ dW_t$. Với $y$ đóng băng, bài dẫn D-bifurcation ở $y_D=0$, trình bày P-bifurcations ở $y_{P\pm}=\pm\sigma^2/2$ và minh họa thay đổi giữa mode ở biên và mode nội miền. Một mốc P có thể xuất hiện trước D dọc theo hướng quét $y$. Kết quả dùng một family density của tham số tĩnh. Bài đề xuất dùng mốc này làm chỉ báo tiềm năng và để mở việc kiểm định trên hệ có drift. (§5, Eqs. (27)–(32), Thm. 5.1, Fig. 6, Refs. [47], [64]–[66])

### Kết quả EWS do bài tạo ra

1. **Stationary variance.** Với $\epsilon=0$, $y<0$ và $\sigma=0.1$, variance từ ba stationary densities tăng khi tiến vào vùng gần bifurcation rồi giảm sát $y=0$ theo thiết lập phản xạ. Bài quy các đỉnh về tác động của điều kiện biên và diễn giải vị trí đỉnh như dấu mốc ứng viên cho vùng mô hình tuyến tính mất độ chính xác. Fold và transcritical cho density bất đối xứng so với OU baseline. Pitchfork giữ đối xứng $x\mapsto-x$. Bài không thấy P-bifurcation trước $y=0$ trong ba thiết lập phản xạ này. (§7, Eqs. (43)–(44), Fig. 9)
2. **Phương sai ở drift hữu hạn.** Phương sai pointwise của các paths còn lại bám gần đường stationary khi còn đủ xa $y=0$. Hai phép tính tách nhau gần ngưỡng, nơi finite drift và quy tắc thoát quỹ đạo trở nên quan trọng. Rolling variance của fold còn nhận phần biến thiên tất định do $x_*(y)$ thay đổi trong cùng cửa sổ. Transcritical và pitchfork có nhánh hút $x_*=0$ trước ngưỡng nên thiếu thành phần baseline biến thiên theo $y$ như ở fold. (§8, Eq. (45), Figs. 10–12)
3. **Autocorrelation.** Với thông số đã chọn, trung bình 10.000 paths tăng ở cả ba normal forms. Đường fold được xấp xỉ bậc hai theo $y$, transcritical và pitchfork xấp xỉ tuyến tính và gần trùng nhau. Đây là mô tả các đường trong Fig. 13. Hai transcritical paths trong Fig. 14 có fitted slopes trái dấu, cho thấy sự khác biệt giữa tín hiệu ensemble và chỉ báo tính từ một trajectory. (§9, Figs. 13–14)

## 06. Methodological Landscape

| Approach | Scientific purpose | Main assumptions | Strengths | Limitations | Primary reference |
|---|---|---|---|---|---|
| Candidate trajectory và normal form | Xét có đoạn rời nhanh từ nhánh hút hay không | Singular limit, hướng slow flow, local genericity hoặc cấu trúc bảo toàn | Chứng minh được theo từng bifurcation | Khoảng cách tới đích và động lực toàn cục cần thông tin thêm | Kuehn §§2–3, Refs. [11–12], [24], [37] |
| Pathwise tube và OU baseline | Định lượng nhiễu động quanh attracting slow manifold và nhận diện chế độ metastable | Normal hyperbolicity, small noise, tọa độ phù hợp | Nối recovery rate với độ rộng dao động | Tuyến tính hóa yếu đi gần bifurcation. Tác động của noise chậm và phép detrend phụ thuộc mô hình | Kuehn §4, Ref. [32] |
| RDS và stationary density | Xác định D/P-bifurcations | Frozen parameter, invariant measure hoặc density tồn tại, điều kiện miền phù hợp | Cho các mốc stochastic tách biệt | Xấp xỉ cho slow drift và khả năng ước lượng từ dữ liệu ngắn cần kiểm tra | Kuehn §5, Refs. [47], [64] |
| Large deviations | Ước lượng first escape qua rào thế | Small additive noise, frozen gradient fold cho barrier | Giải thích tại sao exit dịch trước bifurcation | Rào giảm trong hệ động. Scaling phụ thuộc model và hướng drift | Kuehn §6, Refs. [32], [56] |
| Fokker–Planck và phép so sánh sample paths | Đối chiếu stationary variance với ensemble và window statistics | Additive noise, mô hình scalar. Bài dùng điều kiện biên khác nhau giữa thiết lập tĩnh và động | Cho thấy tác động của điều kiện biên, drift và estimator | Các statistics có điều kiện sống sót và cửa sổ mang ý nghĩa khác nhau | Kuehn §§7–9, Eqs. (39)–(45) |

### Thiết kế phần nghiên cứu nguyên gốc

- **Base model và biến quan sát.** Chọn ba drift scalar $f_1=-y-x^2$, $f_2=yx-x^2$, $f_3=yx+x^3$ từ các normal forms cổ điển, thêm $dy_t=\epsilon\,dt$ và additive Brownian noise vào $x$. Quan sát trực tiếp $x$, dùng $y$ đã biết để đồng bộ hóa paths. Trong mô phỏng, $y=\epsilon t$ sau khi chọn gốc thời gian tại $y=0$. §4 giới thiệu noise trên cả hai biến rồi tập trung vào $\sigma_g=0$. Ví dụ multiplicative noise và stochastic van der Pol dùng thiết lập riêng. (§§2, 4–8, Eqs. (16), (28), (38)–(43))
- **Thiết lập quasi-static.** Với $y$ cố định và dòng xác suất bằng 0, $p_s^y(x)=Z_y^{-1}\exp\{(2/\sigma^2)\int_{x_0}^x f(w,y)\,dw\}$ trên miền tương ứng. Miền Eq. (43) lần lượt là $(-\sqrt{-y},\infty)$, $(y,\infty)$ và $(-\sqrt{-y},\sqrt{-y})$, đặt biên phản xạ tại các cân bằng đẩy hữu hạn. Cố định $\sigma$ và tính variance bằng tích phân trên từng miền. (§7, Eqs. (40)–(44), Fig. 9)
- **Thiết lập động và tiêu chí exit.** Figs. 10–11 loại một path khỏi phép tính variance tại mọi $y>y_c$ sau khi nó thoát qua biên Eq. (43) lần đầu ở $y_c$. Trong §9, fold và transcritical bị đánh dấu thoát khi rời miền $x>-1$, pitchfork khi rời miền $-1<x<1$. $y=0$ là ngưỡng bifurcation lý thuyết. Các biên trên định nghĩa operational exit theo từng phân tích. Vạch đỏ ở Fig. 1 là mốc đổi hành vi chọn bằng quan sát trực quan. (§§1, 8–9, Figs. 1, 10–11)
- **Ước lượng từ dữ liệu.** Eq. (45) dùng $V(t^*)=(1/N^*)\sum_{t_j\in[t^*-s,t^*]}(x_{t_j}-\bar x)^2$. Cửa sổ trailing chỉ dùng điểm tới $t^*$. Fig. 11 báo cáo đường tổng hợp từ 1.000 paths, còn Fig. 12 minh họa cách tính trên một path. §9 ước lượng lagged autocorrelation bằng các cặp điểm ở khoảng cách lag trong đoạn ngắn, rồi so sánh ensemble với hai paths riêng. Định nghĩa lag theo lưới và chuẩn hóa ACF cần xác minh trước khi triển khai. (§§8–9, Figs. 11–14, xem §09 hồ sơ)
- **Validation và khả năng tái lập.** Kiểm tra bằng chứng minh ở limit, đối chiếu nghiệm Fokker–Planck với mô phỏng và dùng các paths cụ thể để giải thích estimator. Euler–Maruyama được nêu rõ cho Eq. (38), Fig. 8. Các §§8–9 báo cáo số paths, $\sigma,\epsilon$, một số cửa sổ và exit criteria. Bước thời gian, seed, điều kiện đầu cho ensemble và chi tiết gộp rolling variance theo paths là `Not reported` ở §§8–9 và captions tương ứng. Training/test, alarm threshold, protocol đánh giá prospective, false-positive/false-negative rates và phân bố lead time là `Not reported`. Chưa chạy tái lập. (§6, Ref. [70], §§8–9)

## 07. Scientific Evidence and Citation Network

| Scientific claim | Supporting evidence | Primary reference | Evidence type | Source location in review |
|---|---|---|---|---|
| Fold, subcritical Hopf, subcritical pitchfork và transcritical thỏa tiêu chí candidate. Hai trường hợp supercritical được xét không thỏa. | Chứng minh trên normal forms theo định nghĩa của bài | Kuehn (2011), original | Mathematical proof | Def. 2.4, Props. 2.5–2.8 |
| Recovery exponent khác giữa fold và ba bifurcations còn lại | Tính eigenvalue của Jacobian trên nhánh hút. Phép toán dùng center manifold theory | Kuehn (2011), original application của kỹ thuật chuẩn | Analytical result | Prop. 2.10, Eq. (9) |
| Slow manifolds tồn tại trên nhánh normally hyperbolic và sự rời nhánh có thể bị trễ | Fenichel persistence, fold exit map và Hopf entry–exit map | Refs. [24]–[26], [37]–[41], secondary | Mathematical proof trong nguồn được dẫn | Thms. 2.1, 3.2–3.3 |
| Noise có thể gây escape trước fold, phụ thuộc $\sigma$ so với $\sqrt\epsilon$ | Tổng hợp large deviations và pathwise estimates, kèm ví dụ van der Pol riêng | Berglund–Gentz [32], secondary. Kuehn (2011), original simulation | Analytical result, numerical simulation | §6, Thm. 6.1, Fig. 8 |
| D-bifurcation và P-bifurcation có thể ở các mốc khác nhau | Invariant measures và stationary density của transcritical với multiplicative noise | Arnold/Boxler [47], [64], secondary đối với D và family density. Kuehn (2011) phân tích mốc P trong ví dụ | Analytical result | §5, Thm. 5.1, Eqs. (28)–(32), Fig. 6 |
| Variance có thể tăng rồi chững hoặc giảm tùy điều kiện đo | Zero-current density, numerical moments và sample paths được sàng theo exit | Kuehn (2011), original | Analytical result, numerical simulation | §§7–8, Figs. 9–12 |
| ACF trung bình tăng trong ba model. Dấu xu hướng của một path có thể đảo | Thí nghiệm số ensemble và hai đường transcritical minh họa | Kuehn (2011), original | Numerical simulation | §9, Figs. 13–14 |
| Variance của Eq. (28) được bài báo cáo là không đơn điệu | Eq. (33) và Fig. 7 xung đột với moments suy trực tiếp từ Eq. (32) | Kuehn (2011), original calculation được báo cáo | `To verify` | §5, Eq. (32)–(33), Fig. 7, xem §09 hồ sơ |

### Original Figure and Table Analysis

| Hình, trang in | Điều kiện và cách đọc | Kết quả được hỗ trợ |
|---|---|---|
| Fig. 1(a–b), 1022 | $x$ theo $t$, fold và transcritical có noise. Vạch đỏ đặt theo đổi hành vi nhìn thấy. | Minh họa trajectories có đoạn rời nhanh. Caption và trục không cung cấp thời gian sự kiện định lượng. |
| Fig. 2(a–b), 1023 | Mặt phẳng $(x,y)$ của Eq. (7). Candidate khi $\epsilon=0$ và nghiệm khi $\epsilon=0.02$, $(x(0),y(0))=(1.2,-0.6)$. | Nghiệm drift hữu hạn rời gần nhưng sau fold theo hướng tăng $y$. |
| Fig. 3(a–d), 1024 | $x$ hoặc hình chiếu $x_1$ theo $y$. Nét liền là ổn định, nét đứt là bất ổn, mũi tên chỉ fast flow. | Minh họa các fast exits được dùng trong chứng minh, cùng nhánh ổn định thay thế của transcritical. |
| Fig. 4, 1025 | $x_1$ theo $y$, subcritical Hopf, $l_1=1$, $\epsilon=0.01$, $(x_1,x_2,y)(0)=(0.3,0.3,-0.5)$. Biên chấm ở $\lvert x_1\rvert=\epsilon$. | Trajectory vào lân cận tại $y_a<0$ và thoát tại $y_r>0$. |
| Fig. 5, 1027 | $x$ theo $y$ của OU baseline, $\epsilon=0.02$, $\sigma=0.1$, $\alpha=1$. Biên $\partial\mathcal N$ xanh, dải $\pm\sigma^2$ đỏ. | Path minh họa lưu trong tube đã chọn. Một path không định lượng xác suất thoát. |
| Fig. 6, 1028 | Bifurcation diagram $x$ theo $y$, $\sigma=\sqrt{0.8}$. Các inset hiển thị density ở $y=\pm0.8,\pm0.2$ cùng các đường minh họa tại hai mốc P. | Mốc D ở 0 và các mốc P tại $\pm0.4$ tách biệt trong ví dụ frozen. |
| Fig. 7, 1029 | $v_s^y$ theo $y>0$, vạch đứng ở $y_{P+}$. Caption dẫn Eq. (33). | Đường được vẽ có cực trị. Cần đối chiếu lại với Eq. (32) trước khi dùng. |
| Fig. 8, 1030 | Mặt phẳng $(x,y)$, path đen, critical manifold xám. $(\epsilon,a,\sigma)=(0.05,1.05,0.1)$, $(x(0),y(0))=(2,2/3)$, dừng ở $\tau=2400$. | Quỹ đạo noisy chuyển động kiểu relaxation gần vùng mà hệ tất định có cân bằng hút. |
| Fig. 9, 1031 | Var theo $y$ tại $\epsilon=0$, $\sigma=0.1$. Fold đỏ, transcritical xanh lá, pitchfork xanh lam. | Cả ba curves có đoạn tăng và cực đại trước 0. Cực đại do thiết lập phản xạ theo §7. |
| Fig. 10(a1–c2), 1032 | Hàng trên Var theo $y$, hàng dưới phần trăm escaped paths. Đen là 1.000 paths với drift, màu là đường của Fig. 9. | Mức escape trước ngưỡng cao hơn ở transcritical và pitchfork trong thiết lập này. Var động và tĩnh phân kỳ gần ngưỡng. |
| Fig. 11(a–c), 1032 | Rolling Var theo $y$ từ Eq. (45), tổng hợp 1.000 paths. Thứ tự fold, transcritical, pitchfork, trục dọc dùng các thang khác nhau. | Fold tăng trên đoạn vẽ. Transcritical và pitchfork đổi hình so với đường quasi-static, với đỉnh gần ngưỡng hơn theo §8. |
| Fig. 12, 1033 | $x$ theo $y$ trên một fold path. Hai đoạn nhánh đỏ chấm có cùng bề rộng $\Delta y\approx0.2861$, ở cuối cửa sổ $y\approx-0.7$ và $-0.02$. Thanh $\mu_j\pm V_j$ được phóng đại hệ số 20. | Cửa sổ gần fold bao phủ dải $x_*(y)$ rộng hơn. Thanh là minh họa variance theo caption, không phải confidence interval. |
| Fig. 13, 1033 | $R$ theo $y$, 10.000 paths mỗi model. Các đường xấp xỉ dày: bậc hai cho fold, tuyến tính cho hai model kia. | Xu hướng tăng trung bình trong thiết lập mô phỏng đã chọn. Hai model transcritical và pitchfork gần trùng nhau. |
| Fig. 14(a–b), 1034 | $R$ theo $y$ ở hai transcritical paths. Panel (a) là ACF theo cửa sổ và (b) là fitted line. | Đường xanh lá dốc lên và đen dốc xuống. Hai ví dụ minh họa heterogeneity, chưa ước lượng được tỷ lệ miss. |

### Quantitative Results

| Result | Value | Unit | Conditions | Source |
|---|---|---|---|---|
| Recovery exponent | $1/2$ fold, $1$ Hopf/pitchfork/transcritical | Không thứ nguyên | Tiến từ nhánh hút tới ngưỡng của fast subsystem | Prop. 2.10, pp. 1024–1025 |
| Fold dynamic exit | $O(\epsilon^{2/3})$ | Tọa độ $y$ của mô hình | Drift hướng về fold, mặt cắt thoát cố định | Thm. 3.2, Fig. 2 |
| Stochastic fold crossover | $\sigma\asymp\sqrt\epsilon$ | Scaling trong normal form | Small-noise/slow-drift limit. Dấu drift cần đối chiếu như §09 | Eq. (36), Thm. 6.1 |
| Crossover được gợi ý cho transcritical/pitchfork | $\sigma\approx\epsilon^{3/4}$ | Scaling trong normal form | Thang trung gian được dẫn từ [32] | Eq. (37) |
| D/P thresholds | $y_D=0$, $y_{P\pm}=\pm0.4$ | Tọa độ $y$ của mô hình | $\sigma=\sqrt{0.8}$, frozen transcritical, multiplicative noise | Thm. 5.1, Fig. 6 |
| Thiết lập pointwise và rolling variance | 1.000 paths, $\sigma=0.1$, $\epsilon=0.02$ | Paths, tham số mô hình | Loại paths đã thoát. Đường quasi-static dùng $\epsilon=0$ | Figs. 9–11 |
| Cửa sổ rolling variance | $s\approx14.3051$, $\Delta y\approx0.2861$ | Fast time $t$, tọa độ $y$ | $\epsilon=0.02$, theo Eq. (45) | §8, Figs. 11–12 |
| Thiết lập ACF | 10.000 paths/model, $\sigma=0.1$, $\epsilon=0.02$, $k=0.002$, đoạn dài $8k$ | Paths, tham số mô hình, lag theo ký hiệu bài | Lưới và đơn vị lag cần xác minh trước khi triển khai. Fig. 14 minh họa 2 paths | §9, Figs. 13–14 |

## 08. Research Gaps and Open Problems

Tác giả nêu các hướng mở sau đây. (§10, pp. 1033–1034)

- Dùng thay đổi spatial structure làm EWS và phát triển stochastic theory cho reaction–diffusion và SPDEs.
- Phân tích đầy đủ stochastic Hopf với hai fast variables, nhất là khi có noise tương quan. Phép giảm radial chỉ giải quyết một lớp noise.
- Mở rộng tới global bifurcations, iterated maps, Poincaré maps và các chỉ báo thích hợp trong chaotic systems.
- Xét nhiều slow variables, folded nodes và khả năng dùng small oscillations làm dấu hiệu trước bước nhảy.
- Định lượng noise làm giảm dynamic delay. Tác giả đặt bài toán phát hiện sớm trước vùng delay rồi mới ước lượng thời điểm rời nhánh.

Các hạn chế tác giả chỉ ra trực tiếp còn gồm hiệu ứng đổi tọa độ và detrending (§4), tính chuyên biệt của ví dụ D/P (§5), tác động của điều kiện biên (§§7–8), khác biệt giữa một path và ensemble, và độ nhạy chưa khảo sát đầy đủ theo $\sigma,\epsilon,k,n$ (§9). Trong §7, dùng vị trí đỉnh của stationary variance làm mốc mất hiệu lực của tuyến tính hóa được nêu như conjecture. Giá trị dự báo của mốc đó còn mở. (§§4–5, 7–10)

## 09. Critical Evaluation

**AI-generated interpretation.** Bài tạo một benchmark có cơ chế đã biết. Phân tích normal form kiểm tra điều kiện tồn tại fast exit. Mô phỏng kiểm tra xu hướng trong một số thiết lập. Phạm vi bằng chứng này cho phép đặt giả thuyết về EWS, nhưng để suy ra cơ chế từ dữ liệu quan sát cần thêm thông tin về hướng slow drift, noise, basin, tọa độ quan sát và outcome. Hai dấu hiệu quen thuộc có thể đổi dưới time-dependent noise, baseline drift hoặc do thành phần mode tới hạn quan sát được yếu. (Căn cứ §§2, 4, 6–9)

**Điều quan trọng khi so sánh các estimators.** Var của stationary reflected density, pointwise Var trên survivors và rolling Var trong một trajectory là ba đại lượng khác nhau. Hình 10 đổi đồng thời $\epsilon$ và điều kiện xử lý biên nên riêng hình này chưa định lượng được phần sai khác do từng yếu tố. Loại paths đã thoát còn thay đổi thành phần ensemble theo $y$. Đánh giá báo động giả và lead time cần đưa các lần không thoát vào tập đánh giá và xác định rõ thời điểm có dữ liệu. (§§7–9, Figs. 9–14)

**Các điểm cần đối chiếu trước khi dùng công thức.**

| Vị trí | Điểm cần kiểm tra | Đối chiếu và hệ quả |
|---|---|---|
| §5, Eqs. (32)–(33), Fig. 7, pp. 1028–1029 | Moment ở Eq. (33) và đường không đơn điệu ở Fig. 7 xung đột với normalized density ở Eq. (32). | **Kiểm tra đại số của hồ sơ.** Trên $x>0$ với $y>0$, Eq. (32) là Gamma với shape $2y/\sigma^2$ và scale $\sigma^2/2$. Từ $\mathrm E[X]=k\theta$ và $\operatorname{Var}(X)=k\theta^2$ suy ra $\mathrm E[X]=y$ và $\operatorname{Var}(X)=y\sigma^2/2$, tăng tuyến tính ở $\sigma$ cố định. Kết luận đổi mode tại $y=\sigma^2/2$ vẫn suy ra từ shape. Fig. 7 chưa dùng được làm benchmark cho variance của density này. |
| §3 trước Thm. 3.2 và §6, Eq. (34), Thm. 6.1 | Hai chỗ ghi chiều drift không nhất quán với việc đi về fold. | Với $f=-y-x^2$ và nhánh hút ở $y<0$, hướng của Eq. (7) là $y'=+\epsilon$, còn đoạn ngay trước Thm. 3.2 in $y'=-\epsilon$. Với $f=y-x^2$ và nhánh hút ở $y>0$, cần $\dot y<0$ để đi về 0, còn Thm. 6.1 ghi $g\equiv1$. Dùng nhánh, hướng và quy ước của nguồn định lý khi tái lập. |
| §6, p. 1029, barrier của Eq. (35) | Thứ tự hai giá trị $U$ trong đẳng thức in ngược dấu của $H>0$. | Thế trực tiếp vào $U=-yx+x^3/3$ cho $U(-\sqrt y)-U(\sqrt y)=4y^{3/2}/3$. Dùng lượng tăng thế từ điểm hút tới điểm đẩy trong hệ số mũ. |
| §4, sau Eq. (23), p. 1027 | Biểu thức in cho Var có hạng $x_0$ dù $x_0$ tất định. | Itô isometry áp dụng trực tiếp cho Eq. (23) cho $\operatorname{Var}(x_\tau)=\sigma^2(1-e^{-2\alpha\tau/\epsilon})/(2\alpha)$. Giới hạn Eq. (24) giữ nguyên. Ở stationary OU, correlation ở lag hữu hạn vẫn dương và tiến về 0 khi lag tăng vô hạn. |
| §9, p. 1032 và Figs. 13–14 | Công thức ACF in mẫu số $(n-k)v^2$ nhưng văn bản gọi $v$ là variance, đồng thời $k$ là số dịch chỉ số trong tổng và có giá trị 0.002 trong mô phỏng. | ACF không thứ nguyên nếu dùng $v$ là standard deviation trong mẫu số đã in. Cần xác minh chuẩn hóa, time unit và bước lấy mẫu để đưa lag thời gian về số mẫu. |

Đã kiểm tra Eq. (32)–(33), Fig. 7 và phát biểu Thm. 6.1 ở bản arXiv v2. Hai vấn đề về moments ở §5 và drift ở Thm. 6.1 cũng xuất hiện ở đó. Chưa tìm được correction chính thức giải quyết các điểm này. [Bản preprint v2](https://arxiv.org/pdf/1101.2899v2) · [Lịch sử bản arXiv](https://arxiv.org/abs/1101.2899)

## 10. Scientific and Methodological Insights

- **Tách bifurcation threshold, exit và cảnh báo.** $y=0$ đặt mốc của frozen model, điều kiện first exit đặt mốc cho từng path động, cửa sổ đặt thời điểm chỉ báo có thể tính. Delay hoặc escape sớm có thể dịch chuyển thứ tự giữa exit và bifurcation. Lead time cần chỉ rõ đang đo tới mốc nào. (§§3, 6, 8–9)
- **Tách dao động khỏi chuyển động của baseline.** Fig. 12 gợi ý so sánh $x_t$ trực tiếp với residual $x_t-x_*(y_t)$ trên cùng đường. **AI-generated interpretation:** trong xấp xỉ quasi-static của fold và một cửa sổ hẹp $\Delta y\ll -y$, đóng góp của nhánh dịch chuyển vào rolling variance xấp xỉ $(dx_*/dy)^2(\Delta y)^2/12$ nếu $y$ được lấy đều. Do $dx_*/dy=-1/(2\sqrt{-y})$, thành phần hình học này tăng ngay cả trong limit tất định. (§8, Fig. 12, Eq. (45))
- **So sánh theo cùng điều kiện quan sát.** Dữ liệu mô phỏng cho phép biết trực tiếp $x$, $y$ và ngưỡng escape. Khi $y$ hoặc mode tới hạn bị ẩn, khả năng phục hồi của estimator cần được kiểm định qua observation model, sampling và noise đo. (§4, Example 4.2, §§8–9)

## 11. Relevance to My Research

**AI-generated interpretation cho hướng Mechanistic Modeling and Early-Warning Indicators of Physiological State Transitions.** Bài cho phép thiết kế một benchmark trong đó cơ chế và ngưỡng có thể kiểm soát. Có thể ghép một normal form với mô hình quan sát $z_i=h(x_{t_i},y_{t_i})+\eta_i$, rồi dùng cùng sampling, noise đo và cửa sổ cho các tình huống B-tipping, B có delay và escape trước ngưỡng. $z_i$ có thể đại diện cho một đặc trưng EEG hoặc tín hiệu sinh lý khác khi có lý do độc lập để liên hệ nó với latent mode. Dẫn chứng về hen và động kinh trong §1 chỉ đặt bối cảnh. Bài cung cấp bằng chứng toán và mô phỏng trên generic models. (§1, §§2–4, 6–9)

- **Câu hỏi ứng viên:** Với cùng warning horizon, quan sát gián tiếp và cửa sổ trailing, recovery rate ước lượng có phân biệt được B-tipping với noise-driven escape hay không? Khi chưa biết $y$, cần xét độ nhận dạng của drift, noise và observation function.
- **Kiểm soát trong benchmark:** Dùng trajectories không tiến tới ngưỡng, trajectories có noise biên độ thay đổi khi stability cố định và trajectories có baseline cong. Dùng nhiều realizations và thiết lập exit chung có ý nghĩa để đo false alarms, miss và lead time cho từng cơ chế.
- **Dữ liệu cần có:** Sampling đủ nhanh so với thời gian hồi phục, đủ chiều dài baseline, event labels hoặc proxy độc lập, timestamps và thông tin can thiệp hay nhiễu đo nếu có. Với dữ liệu theo người, tách tập đánh giá theo người và giữ các khoảng không có sự kiện để ước lượng false alarms. Các điều kiện này là thiết kế ứng viên, chưa được kiểm nghiệm bởi Kuehn (2011).

## 12. Literature Connections and Future Reading

| Tài liệu | Vai trò trong lần đọc sau | Trạng thái nguồn trong hồ sơ |
|---|---|---|
| Marten Scheffer et al. (2009), *Early-warning signals for critical transitions* | Tổng quan EWS thúc đẩy bài, Ref. [1]. | Xác minh theo References và định danh bài. Full text `Not reviewed`. [Nature](https://doi.org/10.1038/nature08227) |
| Neil Fenichel (1979), *Geometric singular perturbation theory for ordinary differential equations* | Điều kiện persistence ở xa mất normal hyperbolicity, Ref. [24]. | Metadata và liên hệ từ Ref. [24]. Full text `Not reviewed`. [Journal of Differential Equations](https://doi.org/10.1016/0022-0396(79)90152-9) |
| Martin Krupa và Peter Szmolyan (2001), *Extending Geometric Singular Perturbation Theory to Nonhyperbolic Points—Fold and Canard Points in Two Dimensions* | Đối chiếu fold exit map và hướng drift của Thm. 3.2, Ref. [37]. | Đối chiếu metadata. Full text `Not reviewed`. [SIAM](https://epubs.siam.org/doi/10.1137/S0036141099360919) |
| Nils Berglund và Barbara Gentz (2006), *Noise-Induced Phenomena in Slow-Fast Dynamical Systems: A Sample-Paths Approach* | Pathwise concentration, first exit, scaling và ảnh hưởng noise lên delay, Ref. [32]. | Đối chiếu metadata và scope từ nhà xuất bản. Full text `Not reviewed`. [Springer](https://link.springer.com/book/10.1007/1-84628-186-5) |
| Christian Kuehn (2013), *A Mathematical Framework for Critical Transitions: Normal Forms, Variance and Applications* | Bản xuất bản của nghiên cứu tiếp nối arXiv:1101.2908 được dẫn ở Ref. [35]. Đọc để mở rộng normal forms và moment scaling. | Đối chiếu metadata và abstract. Full text `Not reviewed`. [Journal of Nonlinear Science](https://link.springer.com/article/10.1007/s00332-012-9158-x) |
| Peter Ashwin, Sebastian Wieczorek, Renato Vitolo và Peter Cox (2012), *Tipping points in open systems: bifurcation, noise-induced and rate-dependent examples in the climate system* | Đặt B/N và rate-induced loss of tracking trong taxonomy về sau. | Đối chiếu metadata và abstract. Full text `Not reviewed`. [Philosophical Transactions A](https://pubmed.ncbi.nlm.nih.gov/22291228/) |
| Carl Boettiger và Alan Hastings (2012), *Quantifying limits to detection of early warning for critical transitions* | Bổ sung thiết kế đánh giá độ nhạy và báo động giả cho EWS. | Đối chiếu metadata và abstract. Full text `Not reviewed`. [Journal of the Royal Society Interface](https://pmc.ncbi.nlm.nih.gov/articles/PMC3427498/) |

**Bước đọc tiếp.** Tác giả trỏ tới Ref. [35] để phát triển moment scaling và ứng dụng, đồng thời đề nghị khảo sát ảnh hưởng của noise lên delay (§10). **AI-generated interpretation:** thứ tự tái lập phù hợp là kiểm tra OU baseline và fold delay, tích phân Eq. (44) cho Fig. 9, sau đó so sánh Fig. 10 ở cùng $\epsilon$ với nhiều cách xử lý miền. Trước khi triển khai Fig. 13, cần xác định time grid và công thức ACF. Các bước này là đề xuất cho nghiên cứu tiếp theo. (§§3–4, 7–10, xem §09 hồ sơ)

## 13. Systematic Data Extraction

| Extraction field | Extracted information | Source location |
|---|---|---|
| Article type | `hybrid`, tổng quan toán học dẫn dắt, có chứng minh và mô phỏng riêng. Publisher label: Research article. | Abstract, §§1–2, 7–10, ScienceDirect |
| Study design | Narrative synthesis, phân tích normal form, Fokker–Planck và computational experiments. | §§1–9 |
| Research problem | Điều kiện để slow drift gây fast exit, noise dịch chuyển sự kiện và EWS phản ánh động lực nào. | §§1–3, 6–9 |
| Research objectives | Tổng quan công cụ toán học, định nghĩa critical transition và đánh giá biểu hiện của EWS trên generic models. | Abstract, §§1, 10 |
| Application domain | Lý thuyết và mô hình tổng quát. Sinh thái, khí hậu, y học và tài chính là bối cảnh. | §1, Refs. [2]–[9] |
| Investigated phenomenon | Loss of normal hyperbolicity, critical slowing down, bifurcation delay, stochastic escape, noise-induced dynamics. | §§2–6 |
| Tipping mechanism | B-tipping, N-tipping và cạnh tranh B–N theo cách đọc hồi cứu. | Def. 2.4, §§3, 6 |
| Mechanism identification status | Chứng minh B-type candidate trong normal forms. Kết quả N/B–N dựa vào pathwise theory được dẫn và ví dụ số. Chưa phân loại từ dữ liệu ứng dụng. | Props. 2.5–2.8, Thm. 6.1, Fig. 8 |
| Theoretical framework | GSPT, bifurcation theory, SDE, RDS, Fokker–Planck, large deviations. | §§2–7 |
| Dynamical model | Fold, subcritical Hopf, subcritical pitchfork, transcritical, OU, stochastic van der Pol. | Eqs. (7)–(8), (22), (28), (38), (43) |
| Model origin | Normal forms cổ điển, Berglund–Gentz, Arnold–Boxler và van der Pol. | §§2, 4–7, Refs. [11–12], [28], [32], [47], [64], [69] |
| Model modifications | Đặt tham số thành biến chậm, thêm noise và áp điều kiện biên theo từng mục đích tính. | Eqs. (3), (16), (38)–(43), §§8–9 |
| State variables | $x$ nhanh, $y$ chậm. Hopf có hai thành phần nhanh. | Eqs. (3), (8), (39) |
| Observable variables | $x_t$ hoặc $x_1$ trong minh họa Hopf. $y_t$ đã biết trong mô hình. | Figs. 1, 4, 9–14 |
| Attractor type | Equilibrium hút trước ngưỡng. Supercritical Hopf có stable small cycles. van der Pol tất định có cân bằng hút cho $a>1$. | §2, Props. 2.5–2.8, §6, Eq. (38) |
| Control parameters | $y$, $\epsilon$, $\sigma$. $l_1$ và $a$ trong các thiết lập riêng. | Eqs. (3), (8), (38)–(39) |
| External forcing | Prescribed slow drift $dy=\epsilon\,dt$ ở normal-form benchmarks. van der Pol có slow feedback nội sinh. | Eqs. (38)–(39) |
| Stochastic noise | Additive fast Brownian noise trong §§6–9. Multiplicative Stratonovich noise ở §5. Noise chậm được đưa vào framework §4. | Eqs. (16), (28), (34), (38)–(39) |
| Transition definition | Mất normal hyperbolicity và tồn tại candidate chuyển từ nhánh slow hút sang fast flow. | Def. 2.4 |
| Transition criterion | Frozen threshold $y=0$. Operational exit theo Eq. (43) cho variance và $x=-1$ hoặc $\lvert x\rvert=1$ cho ACF. | §§2, 8–9, Figs. 10–11 |
| Analysis methodology | Normal forms, eigenvalues, entry–exit, stationary density, pointwise ensemble variance, rolling variance và ACF. | §§2–9 |
| EWS / Predictors | Recovery exponent, variance, autocorrelation, density shape và mốc P ứng viên. Khả năng dùng từng dấu hiệu phụ thuộc model và regime. | Prop. 2.10, §§5, 7–9 |
| Validation strategy | Chứng minh, analytical cross-check và đối chiếu numerical paths. Empirical validation `Not applicable` với thiết kế của bài. | §§2–4, 7–9 |
| Evidence type | Literature synthesis, mathematical proof, analytical result, numerical simulation. | §§2–9 |
| Evidence origin | Original: candidate criteria, normal-form checks, EWS analysis và simulations. Secondary: Fenichel, delay, Arnold–Boxler D-bifurcation, pathwise/escape theory. | Def. 2.4, Props. 2.5–2.10, Figs. 8–14, Thms. 2.1, 3.2–3.3, 4.1, 5.1, 6.1 |
| Main scientific findings | Delay và escape sớm tách exit khỏi ngưỡng bifurcation. Chỉ báo ensemble tăng trong mô hình đã chọn. Biên, hình học và cửa sổ làm thay đổi statistics. | §§3, 6–9 |
| Main quantitative results | Exponent $1/2$ và $1$, fold delay $O(\epsilon^{2/3})$, noise crossover $\sigma\asymp\sqrt\epsilon$. Variance: 1.000 paths. ACF: 10.000 paths/model, $k=0.002$. | Prop. 2.10, Thms. 3.2, 6.1, Figs. 10–14 |
| Authors' limitations | Chuyển tọa độ, noise type, phản xạ so với escape, single path, phụ thuộc vào lựa chọn lag và cửa sổ. | §§4–5, 7–10 |
| Alternative explanations | Baseline cong làm tăng rolling variance, phản xạ dồn density, stochastic escape và lựa chọn survivors làm đổi statistics gần ngưỡng. | §§6–9, Figs. 9–12 |
| Author-identified research gaps | Spatial EWS, SPDEs, stochastic Hopf, global bifurcations, chaos, nhiều slow variables và noise–delay. | §10, items (a)–(f) |
| Code availability | `Not reported` trong bài. Chưa xác minh repository chính thức. | §§6, 8–9, Acknowledgements, ScienceDirect |
| Data availability | `Not reported` đối với tệp mô phỏng hoặc trajectories. Kết quả hiển thị bằng hình. | Figs. 1, 5, 8–14, Acknowledgements |
| Reproduction status | Chưa chạy mô phỏng. Đã đối chiếu nguồn và kiểm tra đại số một số công thức. | Hồ sơ §§06, 09 |
| Research relevance | Benchmark cho B/N-dependent warning và ảnh hưởng observation model lên physiological time series. Ứng dụng sinh lý là đề xuất của hồ sơ. | Hồ sơ §11, dựa trên §§2–4, 6–9 của bài |

## 14. Personal Research Notes

Awaiting personal research notes.

## Revision History

- **2026-12-01** — Tạo hồ sơ từ PDF xuất bản, kiểm tra metadata và trùng lặp, đối chiếu hình và phương trình, ghi các sai biệt cần kiểm tra trước khi tái lập.
