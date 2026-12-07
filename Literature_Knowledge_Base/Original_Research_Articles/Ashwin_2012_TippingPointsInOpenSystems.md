---
schema_version: "1.0"

paper_id: Ashwin_2012_TippingPointsInOpenSystems
title: "Tipping points in open systems: bifurcation, noise-induced and rate-dependent examples in the climate system"
authors:
  - Peter Ashwin
  - Sebastian Wieczorek
  - Renato Vitolo
  - Peter Cox
year: 2012
journal: "Philosophical Transactions of the Royal Society A: Mathematical, Physical and Engineering Sciences"
volume: "370"
issue: "1962"
pages: "1166–1184"
doi: "10.1098/rsta.2011.0306"
url: "https://doi.org/10.1098/rsta.2011.0306"
pdf_path: "paper/2 Tipping points in open systems: bifurcation, noise-induced and rate-dependent examples.pdf"

publisher_article_type: null
article_type: original_research
article_subtypes: [theoretical, computational]
classification_reason: "Đóng góp chính là tiêu chuẩn giải tích cho R-tipping (§2), phân tích các mô hình phi tuyến (§3) và thí nghiệm số đối chứng ba cơ chế trên mô hình cân bằng năng lượng (§4). Tài liệu dẫn ở §1 và §5 tạo bối cảnh cho các kết quả nguyên gốc."
classification_confidence: high

research_group: methodological
research_topics: [critical-transitions, tipping-theory, nonlinear-dynamics, mechanistic-modeling, dynamical-characterization, early-warning-signals]
application_domains: [climate-dynamics]
phenomena: [loss-of-tracking, stochastic-escape, bifurcation-delay, fast-excursion]
tipping_mechanisms: [B-tipping, N-tipping, R-tipping, B-R-interaction]
theoretical_concepts: [quasi-static-equilibrium, tipping-radius, co-moving-frame, basin-boundary, saddle-node-bifurcation, subcritical-Hopf-bifurcation, folded-saddle, geometric-singular-perturbation]
dynamical_models: [linear-tracking-model, saddle-node-normal-form, subcritical-Hopf-normal-form, fast-slow-system, Sutera-Fraedrich-energy-balance-model]
research_methods: [linear-response, stability-analysis, phase-plane-analysis, bifurcation-analysis, singular-perturbation, numerical-ODE-simulation, numerical-SDE-simulation]

evidence_types: [mathematical-proof, analytical-result, numerical-simulation, literature-synthesis]
evidence_origin: [original, secondary]

reading_status: unknown
reading_depth: unknown
note_status: source-checked
source_review_scope: "Đọc bản xuất bản §§1–5, Figs. 1–8, Tables 1–2 và References (PDF 1–19), correction của Hobbs et al. (2013) ở PDF 20–21, đối chiếu chọn lọc arXiv v5 và kiểm tra đầu ra hai notebook tái lập nội bộ. Full text của các bài dẫn ở §11 chưa được đọc trong lần rà soát này."
human_verified: false

date_first_read: null
date_reviewed: "2026-12-07"
last_updated: "2026-12-07"

discovery_source: null
inclusion_reason: "Đặt nền tảng phân biệt cơ chế B-, N- và R-tipping, thiết kế đối chứng bằng forcing và xác định giới hạn của các early-warning indicators dựa trên ổn định cục bộ."

code_url: null
data_url: null
supplementary_materials: []
correction_or_erratum: "Hobbs et al. (2013), doi:10.1098/rsta.2013.0098, PDF 20–21. Sửa dấu của công thức nghiệm ở §2 và điều kiện đủ ở §2(b) cho drift biến thiên."

tags: [open-systems, rate-induced-tipping, bifurcation-induced-tipping, noise-induced-tipping, tracking, tipping-thresholds, reproducibility]
---
# Ashwin et al. (2012) — Tipping points in open systems: bifurcation, noise-induced and rate-dependent examples in the climate system

## 01. Research Overview

Một hệ mở có thể rời chế độ hoạt động vì attractor mất ổn định, vì nhiễu đẩy trạng thái ra khỏi vùng thu hút, hoặc vì attractor dịch chuyển nhanh hơn khả năng bám của hệ. Bài gọi ba cơ chế này là **B-tipping**, **N-tipping** và **R-tipping**. Đóng góp trung tâm là lý giải R-tipping bằng độ trễ giữa quỹ đạo và quasi-static equilibrium (QSE), rồi kiểm tra cơ chế bằng các mô hình chọn sao cho có thể xác định được ngưỡng và nguồn gốc của sự mất bám. (§§1–3, pp. 1166–1180)

**Phân loại.** Đây là **original research** về lý thuyết và mô phỏng. Tiêu chuẩn cho mô hình tuyến tính (§2), kết quả về chuyển động tương đối và nếp gấp (§3), cùng thiết kế ba cơ chế tách biệt trong một mô hình khí hậu (§4) là bằng chứng do tác giả tạo ra. Các thảo luận về nhiễu khí hậu, slow passage và early warning dựa một phần trên tài liệu dẫn. Nhãn article type cụ thể của publisher chưa xác minh được. (§§1–5)

**Nguồn và phiên bản.** Bài đăng trực tuyến ngày 30/01/2012, thuộc số 370(1962) ngày 13/03/2012, pp. 1166–1184. Trang in 1166–1184 tương ứng PDF 1–19. Hai trang cuối của chính PDF là correction năm 2013. Bản tác giả arXiv v5 có §2.2 đã sửa, với hệ thống đánh số phương trình riêng. Hồ sơ sử dụng số mục và phương trình của bản xuất bản khi dẫn bài năm 2012. [PDF nguồn](<../../paper/2 Tipping points in open systems: bifurcation, noise-induced and rate-dependent examples.pdf>) · [Bản tác giả và metadata số tạp chí](https://arxiv.org/abs/1103.0169) · [Hồ sơ thư mục tại UCC](https://research.ucc.ie/en/publications/tipping-points-in-open-systems-bifurcation-noise-induced-and-rate/) · [Correction](https://doi.org/10.1098/rsta.2013.0098)

## 02. Background and Motivation

Bài đặt vấn đề từ các giải thích cho thay đổi khí hậu đột ngột. Trong cách tiếp cận của Hasselmann, biến thiên thời tiết nhanh có thể tác động như nhiễu lên thành phần khí hậu chậm. Sutera dùng mô hình cân bằng năng lượng của Fraedrich để nghiên cứu stochastic escape. Một dòng nghiên cứu khác theo dõi bifurcation của hệ đóng băng tham số và tìm dấu hiệu critical slowing down, chẳng hạn thay đổi autocorrelation sau detrending. Các kết quả được dẫn ở đây là **secondary evidence**. (§1, pp. 1166–1168, refs. [3–5, 11–19])

Một khoảng trống là tốc độ forcing có thể thay đổi kết cục ngay khi đường đi tham số vẫn giữ attractor ổn định ở mọi giá trị đóng băng. Ví dụ compost-bomb đã gợi ý khả năng đó. Điều kiện phân tách thang thời gian $k_{\mathrm{drift}}\ll k_{\mathrm{crit}}\ll k_{\mathrm{stab}}$ phục vụ một số cách phân tích B-tipping bằng chuỗi thời gian và cần được kiểm tra theo hệ. (§1, Eq. (1.3), ref. [20])

## 03. Research Problem and Contributions

**AI-derived interpretation.** Câu hỏi của bài có thể diễn đạt là khi nào quỹ đạo rời trạng thái đang bám dù trạng thái ấy vẫn ổn định trong mọi frozen system, và làm thế nào cô lập nguyên nhân này khỏi bifurcation và nhiễu. (§1, pp. 1168–1170)

- Thiết lập mô hình tuyến tính có **tipping radius**, biểu diễn độ trễ bằng tích phân lịch sử forcing và tìm điều kiện đủ trong một số lớp drift. Dùng correction năm 2013 cho trường hợp drift biến thiên. (§2, Eqs. (2.1)–(2.8), correction)
- Xác định các ngưỡng R-tipping của saddle–node và Hopf co-moving, rồi khảo sát fast–slow dynamics khi quỹ đạo tiến tới folded critical manifold. (§3, Eqs. (3.1)–(3.23))
- Dùng cùng một energy-balance model để minh họa độc lập B-, N- và R-tipping bằng ba cách thay đổi forcing. (§4, Fig. 7, Table 2)

## 04. Theoretical Foundations

### Frozen system, attractor và cơ chế rời chế độ

Xét $\dot x=f(x,\lambda(t))$ hoặc $dx=f(x,\lambda(t))\,dt+g(x)\,dW_t$. Giữ $\lambda$ cố định để thu được **frozen system**. Attractor được xét trong họ hệ này gọi là **quasi-static attractor**. Nếu attractor là cân bằng, ký hiệu $\tilde x(\lambda)$ và gọi là QSE. Trong hệ mở, sự dịch chuyển của QSE tạo ra độ trễ và quỹ đạo có thể rời vùng đang bám dù tính ổn định cục bộ của QSE còn nguyên. (§1, Eqs. (1.1)–(1.2), Figs. 1–2)

| Cơ chế  | Đối tượng quyết định chuyển trạng thái                                               | Dấu hiệu động lực trong bài                                                                                                                      |
| --------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| B-tipping | Nhánh attractor của frozen system và bifurcation                                            | Nhánh ấm biến mất tại saddle–node. Thời điểm quỹ đạo rời nhánh có thể trễ hơn bifurcation. (§1, §4)                                |
| N-tipping | Nhiễu, basin và ngưỡng thoát                                                              | Quỹ đạo ngẫu nhiên có thể thoát khỏi attractor dù drift và QSE cố định. (§1, §4)                                                       |
| R-tipping | Tốc độ và lịch sử dịch chuyển tương đối giữa trạng thái, attractor và ngưỡng | Trajectory mất tracking tại một số forcing profile. Ngưỡng có thể là basin boundary hoặc vùng mất slow tracking gần nếp gấp. (§§2–4) |

### Linear response và correction cho drift biến thiên

Đặt $q(t)=\tilde x(\lambda(t))$, $r_q(t)=\dot q(t)$. Mô hình $\dot x=M(x-q)$ có $M$ hằng, ổn định mũ và chỉ có hiệu lực khi $\lVert x-q\rVert<R$. Sau khi ảnh hưởng từ điều kiện đầu đã suy giảm, tích phân biến thiên hằng số cho

$$
x(t)-q(t)=-\int_0^\infty e^{Mu}r_q(t-u)\,du.
$$

Với drift hằng $r_q$, lag là $M^{-1}r_q$. Tracking được bảo đảm nếu $\lVert M^{-1}\rVert\lVert r_q\rVert<R$. Chặn dưới $\lVert M\rVert^{-1}\lVert r_q\rVert>R$ bảo đảm có tipping trong mô hình với steady drift và lịch sử bám phù hợp. Với hướng drift đã biết, dùng trực tiếp $\lVert M^{-1}r_q\rVert$. (§2, Eqs. (2.1)–(2.8), pp. 1170–1171)

**Correction.** Dấu trước tích phân trong nghiệm với điều kiện đầu hữu hạn giữa Eqs. (2.1)–(2.2) là dấu trừ. Với drift biến thiên, đặt $r_{\max}(t)=\sup_{s\le t}\lVert r_q(s)\rVert$. Từ $\lVert e^{Mu}\rVert\le c\,e^{-\beta u}$ với $c,\beta>0$, điều kiện đủ tránh tipping đến $t$ là $(c/\beta)r_{\max}(t)<R$. Eq. (2.9) của bản in được khôi phục trong trường hợp vô hướng $M<0$ với $c=1$ và $\beta=-M$. Thay thế Eq. (2.10) bằng điều kiện đủ $\lVert M\rVert^{-1}\lVert \tilde r(t)\rVert>R$, trong đó

$$
\tilde r(t)=r_q(t)-\int_0^\infty e^{Mu}\,\dot r_q(t-u)\,du.
$$

Chặn này phụ thuộc lịch sử drift. Các biểu thức dùng nghiệm có lịch sử đủ dài như Eq. (2.3). Khi khởi tạo ở thời điểm hữu hạn, cần giữ số hạng quá độ từ sai lệch ban đầu. $R/\lVert r_q\rVert$ là thang thời gian đi qua một khoảng bằng tipping radius, hữu ích khi so với thời gian phục hồi. (§2(b), p. 1172 và PDF 20–21). [Hobbs et al. (2013)](https://doi.org/10.1098/rsta.2013.0098) · [arXiv v5, §2.2 đã sửa](https://arxiv.org/html/1103.0169v5#S2.SS2)

## 05. Research Methodology

### 5.1. Overall Research Workflow

1. Chọn một subsystem được tác động bởi input $\lambda(t)$ và xác định attractor của frozen system. (§1, Fig. 1)
2. Tách độ trễ do drift khỏi tốc độ phục hồi bằng mô hình tuyến tính. (§2)
3. Dùng hệ co-moving khi drift đều, hoặc phân tích critical manifold và biên kết cục khi drift biến thiên. (§3)
4. Trong mô hình khí hậu, thay đổi riêng đường đi tham số, cường độ nhiễu hoặc tốc độ dọc đường đi. Đối chiếu quỹ đạo với QSE. (§4, Fig. 7)

### 5.2. Base Model or Dataset

- **Saddle–node normal form.** $\dot x=(x+\lambda)^2-\mu$, $\mu>0$, $\dot\lambda=r$. Hai QSE đóng băng là $x=-\lambda\pm\sqrt\mu$, dấu trừ ổn định. Đổi biến $y=x+\lambda$ cho $\dot y=y^2+r-\mu$. Với $r<\mu$, $A$ tại $y=-\sqrt{\mu-r}$ hút và $B$ tại $y=\sqrt{\mu-r}$ đẩy. (§3(a), Eqs. (3.1)–(3.3))
- **Subcritical Hopf normal form.** $z=x+iy$, $\dot z=F(z-\lambda)$, $F(w)=(-1+i\omega)w+\lvert w\rvert^2 w$. Frozen QSE $z=\lambda$ có trị riêng $-1\pm i\omega$. Với $\omega\ne0$, chu trình đẩy bán kính 1 là biên basin của QSE đóng băng. Drift đều cho $\dot w=F(w)-r$ trong hệ co-moving. (§3(b), Eqs. (3.4)–(3.6))
- **Fast–slow system.** $\varepsilon\dot x_1=x_2+\lambda+x_1(x_1-1)$, $\dot x_2=-P_N(x_1)$ với $P_N(x_1)=\sum_{n=1}^N x_1^n$ và $N$ lẻ. $x_1$ nhanh, $x_2$ chậm. Cân bằng đóng băng duy nhất $(0,-\lambda)$ ổn định, và bài nêu ổn định tiệm cận toàn cục khi $N\ge5$. Critical manifold $x_2=-\lambda+x_1(1-x_1)$ hút với $x_1<1/2$ và đẩy với $x_1>1/2$, gặp nhau tại fold. Hình 6 dùng $N=1$. (§3(c), Eqs. (3.12)–(3.14), Fig. 6)
- **Sutera–Fraedrich energy-balance model.** $T$ là nhiệt độ trung bình bề mặt đại dương, quan sát trực tiếp trong mô phỏng. Mô hình đóng năng lượng $c\dot T=R_\downarrow-R_\uparrow$, với $R_\downarrow=\mu I_0(1-a_2+b_2T^2)/4$ và $R_\uparrow=e_{\mathrm{SA}}\sigma T^4$. Theo Eqs. (4.1)–(4.2), đặt $k=I_0/(4e_{\mathrm{SA}}\sigma)$ thì
  $$
  f(T)=\frac{e_{\mathrm{SA}}\sigma}{c}\left(-T^4+b_\mu T^2-d_\mu\right),
  \qquad b_\mu=k\mu b_2,\qquad d_\mu=k\mu(a_2-1).
  $$

  Khi thêm nhiễu, $dT=f(T)\,dt+\sqrt{\nu}\,dW_t$. Xem §08 về hệ số $c^{-1}$ thừa trong Eq. (4.3) và đơn vị của $\nu$. Hai QSE dương trong các chế độ xét là $T_\pm=\sqrt{(b_\mu\pm\sqrt D)/2}$ với $D=b_\mu^2-4d_\mu$. $T_+$ hút, $T_-$ đẩy khi $D>0$. (§4, Eqs. (4.1)–(4.4), Tables 1–2)

Dataset quan trắc, cohort và acquisition là **Not applicable** đối với thiết kế của bài. Các đường trong Figs. 3–7 là biểu diễn động lực hoặc mô phỏng, với quỹ đạo là đơn vị phân tích. (§§3–4)

### 5.3. Model Assumptions

Các hệ mô hình hóa forcing từ subsystem bên ngoài qua input được chỉ định. §2 giả định $M$ và $R$ hằng, lịch sử tracking đủ dài, đạo hàm QSE bị chặn khi dùng khai triển lag. §3(c) phân tích hình học ở giới hạn $\varepsilon\to0$ rồi minh họa với $\varepsilon$ hữu hạn. §4 gom khí hậu thành một biến nhiệt độ với nhiệt dung hiệu dụng của lớp đại dương trộn đều và albedo bậc hai. Nhiễu N-tipping là Wiener cộng tính. (§§1(a), 2, 3(c), 4)

### 5.4. Model Construction and Modification

| Component             | Original structure                                                     | Modification                                                                           | Scientific purpose                                                     | Source                                      |
| --------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------- |
| Linear model          | Phục hồi tuyến tính quanh cân bằng                               | Cho cân bằng dịch chuyển theo $\lambda(t)$ và giới hạn miền bằng $R$      | Tách lag khỏi bifurcation và nhiễu                                 | §2, Eq. (2.1)                              |
| Saddle–node và Hopf | Normal forms với tham số đóng băng                                | Dịch chuyển vị trí QSE và dùng tọa độ co-moving cho drift đều               | Tìm ngưỡng tracking qua invariant line hoặc bifurcation co-moving  | §3(a,b), Eqs. (3.1)–(3.11)                |
| Fast–slow            | Hệ nhanh–chậm có nếp gấp, liên hệ compost-bomb                 | Đặt $\dot\lambda=r$ hoặc $\dot\lambda=r e^{-\lambda}$                           | Tách loss of tracking gần fold khỏi mất ổn định của frozen QSE | §3(c), Eqs. (3.12)–(3.23), refs. [20–23] |
| Mô hình khí hậu   | Cân bằng bức xạ của Fraedrich, phiên bản stochastic của Sutera | Giảm $\mu$, thêm nhiễu riêng, hoặc dịch chuyển $(a_2,b_2)$ với $D$ hằng | Cô lập B-, N- và R-tipping trong cùng hệ                          | §4, refs. [4,5], Table 2                   |

### 5.5. Research and Experimental Design

| Thiết lập         | Điều kiện và biến thay đổi trong bản in                                                                                                                                                                                                                                            | Đối chứng hoặc so sánh                                                                                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Saddle–node steady | $\mu>0$, ba miền $r<\mu$, $r=\mu$, $r>\mu$. Eq. (3.3) có phụ thuộc $x_0+\lambda_0$.                                                                                                                                                                                          | Cùng hai QSE đóng băng, thay tốc độ và vị trí đầu so với invariant threshold. (§3(a), Fig. 3)                                                                       |
| Hopf steady         | So sánh $\omega=0.25$ và $1.25$ và quét $(\omega,r)$.                                                                                                                                                                                                                            | Bifurcation của tracking equilibrium đổi giữa fold và subcritical Hopf. (§3(b)(i), Fig. 4)                                                                                  |
| Hopf unsteady       | $\dot\lambda=r\lambda(\Delta-\lambda)$, $\Delta=8$, $(x_0,y_0,\lambda_0)=(0.4,0.5,0.0001)$. Caption ghi $\rho=4.76$ và $4.8$.                                                                                                                                                   | Cùng biên độ dịch chuyển, thay tốc độ. Cách khớp scale giữa Eq. (3.10) và caption, cùng $\omega$ riêng của hình, ghi tại §08. (§3(b)(ii), Fig. 5)           |
| Fast–slow          | $\varepsilon=0.01$, $N=1$. Drift đều $r=0.4,0.6$. Drift logarit $r=0.7,1$, điều kiện đầu tại gốc cho (b).                                                                                                                                                                 | Đối chiếu tracking và vượt fold cho từng luật drift. (§3(c), Fig. 6)                                                                                                     |
| Khí hậu R         | $\mu=1$, $\nu=0$, $T(0)=290\,\mathrm K$. $\dot\lambda=r\lambda(1-\lambda)$, $r=0.18,0.19\,\mathrm{yr}^{-1}$. $b_2$ nội suy từ $1.690\times10^{-5}$ đến $1.8350\times10^{-5}\,\mathrm{K^{-2}}$. $a_2$ tăng từ $1.6927$ đến khoảng $1.8168$ theo $D$ hằng. | Cùng đường đi và QSE tại hai đầu, thay tham số tốc độ. Giá trị $\lambda(0)$ in và dùng khi tái lập được đối chiếu ở §08. (§4, Fig. 7(a,b), Table 2) |
| Khí hậu N         | $\mu=1$, $a_2=1.6927$, $b_2=1.690\times10^{-5}\,\mathrm{K^{-2}}$, $\nu=1.0$ theo quy ước năm.                                                                                                                                                                                   | Deterministic drift cố định, mô phỏng một realization thoát. (§4, Fig. 7(c), Table 2)                                                                                     |
| Khí hậu B         | $\nu=0$, $a_2=1.2$, $b_2=1.04\times10^{-5}\,\mathrm{K^{-2}}$, $\mu(t)=1-0.0004t$ với $t$ tính bằng năm.                                                                                                                                                                      | Quỹ đạo và hai nhánh QSE tiến đến fold theo ramp. (§4, Fig. 7(d), Table 2)                                                                                               |

### 5.6. Transition Definition and Criteria

**Ngưỡng lý thuyết** có dạng bán kính $R$ của mô hình tuyến tính, invariant line $B$ hoặc điểm hợp nhánh ở §3(a), mất ổn định của co-moving equilibrium ở Hopf steady, hoặc fold và stable manifold của folded saddle ở fast–slow. Với forcing logistic của Hopf, liên hệ heteroclinic từ $(z,\lambda)=(0,0)$ đến chu trình đẩy ở $\lambda=\Delta$ là cơ chế biên do tác giả nêu, ở dạng đề xuất để tính $r_c$. (§2; §3(a–c))

Trong §4, phân biệt **vị trí B-fold** ($D=0$) với thời điểm quỹ đạo hạ nhiệt. Với N-tipping, quỹ đạo thoát qua $T_-$ đóng băng. Với R-tipping, so sánh tracking với thoát khi $T_-$ dịch chuyển và $D>0$. Nhiệt độ ở mép hình và ngưỡng dừng tích phân trong notebook là mốc **operational** để đối chiếu quỹ đạo. Chúng không phải ngưỡng lý thuyết của cả ba cơ chế. (§4, Fig. 7 và hai notebook tái lập)

### 5.7. Mechanism Investigation

Trong hệ co-moving, bifurcation theo **tham số tốc độ** $r$ thay đổi khả năng tracking giữa hai thí nghiệm. Với mỗi thí nghiệm steady drift, $r$ giữ cố định và frozen QSE gốc vẫn ổn định. Trong fast–slow system, nếp gấp làm mất normal hyperbolicity của critical manifold. Điều đó khác với bifurcation của frozen QSE tại $(0,-\lambda)$. Với mô hình khí hậu, điều kiện $D>0$ hằng kiểm soát sự tồn tại và dấu ổn định của hai QSE trong kịch bản R. (§3(a–c), §4)

### 5.8. Mathematical and Computational Methods

| Method                                      | Scientific purpose                             | Implementation logic                                                                                                                                             | Assumptions                                                                                                              | Source                      |
| ------------------------------------------- | ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | --------------------------- |
| Variation of constants, chặn chuẩn        | Ước lượng lag và điều kiện đủ        | Tích phân semigroup với drift, tách thành phần tức thời và lịch sử                                                                                    | Ổn định mũ, miền hợp lệ $R$, khởi tạo phù hợp                                                               | §2, correction             |
| Phase plane và đổi tọa độ co-moving   | Tìm invariant threshold khi forcing đều     | Giải cân bằng của $\dot y=y^2+r-\mu$ hoặc $\dot w=F(w)-r$                                                                                               | Drift đều, phân tích cục bộ cho tracking equilibrium                                                               | §3(a,b)(i)                 |
| Trace, determinant và equilibrium branches | Xác định fold, Hopf và Bogdanov–Takens    | Đặt $s=\lvert w_e\rvert^2$, giải $r^2=s[(s-1)^2+\omega^2]$, rồi kiểm tra $\operatorname{tr}J=4s-2$ và $\det J=\omega^2+(s-1)(3s-1)$                | Tiêu chuẩn Hopf cần $\det J>0$. Phân loại dưới tới hạn dùng cấu trúc chu trình báo cáo trong Fig. 4(c). | §3(b), Eqs. (3.6)–(3.9)   |
| Singular reduction và desingularization    | Tìm giới hạn tracking ở fast–slow fold    | Chiếu lên $S$ và dùng $dt/d\tau=1-2x_1$. Trong drift đều, $\frac{dx_1}{d\tau}=r-P_N(x_1)$. Trong drift logarit, thay $r$ bằng $r e^{-\lambda}$. | $\varepsilon\to0$, chiều thời gian đảo trên nhánh đẩy                                                          | §3(c), Eqs. (3.15)–(3.23) |
| Frozen equilibria và tích phân ODE/SDE   | Đối chiếu quỹ đạo với nhánh hút/đẩy | Giải phương trình bậc hai theo $T^2$, dùng forcing và nhiễu của Table 2                                                                               | Mô hình một biến, Wiener cộng tính trong N-tipping                                                                 | §4, Fig. 7                 |

### 5.9. Data Analysis, Detection and Prediction

Bài thảo luận detrending và autocorrelation dựa trên công trình trước, đặc biệt Dakos et al. [14]. Bài không triển khai feature extractor, detector hoặc predictor trên các trajectory ở Figs. 3–7. Training, testing, metrics, lead time và false alarm là **Not applicable**. Tác giả đặt câu hỏi liệu các phương pháp gần bifurcation có thể dùng trong hệ co-moving cho một số R-tipping hay không. Đây là giả thuyết phương pháp, chưa phải kết quả dự báo. (§1, p. 1167, §5, pp. 1182–1183)

### 5.10. Validation Strategy

§2–3 đưa ra analytical checks và cơ chế trên normal forms. Figs. 4–7 minh họa số các kết cục trong cấu hình được chọn. Fig. 7(a,b) giữ đường đi tham số khi thay rate và Fig. 7(c,d) đối chiếu các cơ chế khác cùng cấu trúc energy-balance model. Phạm vi kiểm định là nội tại mô hình. Bài không làm empirical validation cho một sự kiện khí hậu hoặc sinh lý cụ thể. (§§2–4)

### 5.11. Reproducibility

| Nguồn          | Thiết lập và phạm vi kiểm tra                                                                                                                                                                                                                                                                                                           |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bản xuất bản | Eqs. (3.1)–(4.4), Figs. 3–7 và Tables 1–2 cung cấp mô hình và nhiều tham số. Mã gốc, dữ liệu độc lập, solver, tolerance, seed và thuật toán tìm ngưỡng số là **Not reported** trong các phần này. Một số điều kiện đầu và frequency của Fig. 5 chưa được ghi rõ.                             |
| Tái lập §3   | Đã chạy notebook tái dựng Figs. 3–6. Tính thêm chu trình Hopf bất ổn bằng periodic boundary-value continuation và Floquet multiplier. Dùng DOP853 cho các ODE nonstiff, Radau cho fast–slow, đối chiếu dung sai và cửa sổ tích phân. Fig. 5 tái tạo hai kết cục có điều kiện theo cách diễn giải ở §08. |
| Tái lập §4   | Đã chạy notebook dựng Fig. 7, kiểm tra drift với cân bằng bức xạ, DOP853 cho phần tất định và Euler–Maruyama cho N-tipping. Đã kiểm tra thay đổi bước trên cùng một Brownian path. Quỹ đạo N là minh họa có seed xác định. Thời điểm của realization gốc chưa tái tạo được.                    |

[Notebook §3](../../Replication_Research/Ashwin_2012_R_tipping.ipynb) · [Notebook §4](../../Replication_Research/Ashwin_2012.ipynb)

## 06. Results and Scientific Evidence

### Main Results

1. **Saddle–node.** Viết $y_0=x_0+\lambda_0$ và giả sử $y_0<\sqrt\mu$. Eq. (3.3) cho $r_c=\mu$ khi $y_0\le0$, và $r_c=\mu-y_0^2$ khi $0<y_0<\sqrt\mu$. Trường hợp thứ hai mất tracking vì ngưỡng đẩy $B$ đi qua điều kiện đầu trong khi $A$ vẫn tồn tại. Ở $r=\mu$, hai invariant lines gặp nhau. (§3(a), Fig. 3)
2. **Hopf steady.** Hội tụ tới một co-moving equilibrium tương ứng theo kịp QSE với offset hữu hạn. Với $\omega^2<1/4$, tracking equilibrium mất tại fold trên nhánh $s_-=(2-\sqrt{1-3\omega^2})/3$. Với $\omega^2>1/4$, nó mất ổn định tại Hopf dưới tới hạn $s=1/2$, $r_H=\sqrt{(1+4\omega^2)/8}$ cho chiều drift dương. Hai cơ chế gặp ở điểm Bogdanov–Takens tại $(\lvert\omega\rvert,r)=(1/2,1/2)$. Dưới ngưỡng Hopf, Fig. 4(c) còn cho thấy chu trình bất ổn giới hạn miền tracking. (§3(b)(i), Eqs. (3.6)–(3.9), Fig. 4)
3. **Hopf unsteady.** Dịch chuyển $\lambda$ từ gần 0 đến 8 cho hai kết cục ở cùng điều kiện đầu. Ở trường hợp chậm hơn, quỹ đạo trở về gần QSE cuối sau quá độ. Trường hợp nhanh hơn rời basin. Tác giả đề xuất dùng kết nối heteroclinic trong hệ mở rộng để đặc trưng ngưỡng cho quỹ đạo xuất phát từ trạng thái tiệm cận trong quá khứ. (§3(b)(ii), Fig. 5)
4. **Fast–slow.** Drift đều có ngưỡng giải tích $r_c=P_N(1/2)=\sum_{n=1}^N 2^{-n}$ ở giới hạn kỳ dị. Với drift logarit, folded saddle nằm tại $(x_1,\lambda)=(1/2,\log[r/P_N(1/2)])$. Stable manifold của folded saddle phân cách các kết cục trong reduced flow. Ngưỡng phụ thuộc điều kiện đầu. Bản in xấp xỉ $0.99$ cho thiết lập Hình 6(b). §08 giải thích khác biệt với kết quả tích phân số. (§3(c), Eqs. (3.19)–(3.23))
5. **Mô hình khí hậu.** Có thể tạo B-, N- và R-tipping độc lập trong cùng một mô hình. B làm mất frozen warm QSE, N giữ nguyên deterministic drift và vượt ngưỡng do nhiễu, R giữ cả hai nhánh và thay rate từ $0.18$ đến $0.19\,\mathrm{yr}^{-1}$. Đây là bằng chứng về khả năng tồn tại của mỗi cơ chế trong mô hình đã chọn. (§4, Fig. 7)

### Original Figure and Table Analysis

| Hình/bảng         | Nội dung, biến và kết luận được hỗ trợ                                                                                                                                                                                                                                                                                                                         |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Figs. 1–2, p. 1169 | Fig. 1 mô tả một subsystem $x$ của hệ mở chịu $\lambda(y)$, rồi thay tín hiệu nội sinh bằng $\lambda(t)$ chỉ định. Fig. 2 vẽ $\lambda(t)$ theo thời gian cho input có nhiễu, input trơn có dao động và ramp tuyến tính. Đây là sơ đồ thiết kế câu hỏi, chưa phải các trajectory chứng minh cơ chế.                     |
| Fig. 3, p. 1173     | Phase portraits theo $(x,\lambda)$. Nét đứt biểu diễn hai QSE. Các đường $A,B$ ở (a) hợp thành $AB$ ở (b) và biến mất ở (c). Frozen QSE còn trong cả ba panel.                                                                                                                                                                                  |
| Fig. 4, p. 1175     | Panel (a) vẽ $(\omega,r)$, đường liền là biên ổn định của tracking equilibrium, với các phần saddle–node và Hopf nối ở BT. Panel (b) vẽ $\Re(w)$ theo $r$ tại $\omega=0.25$. Panel (c) dùng $\omega=1.25$ và có thêm cực trị $\Re(w)$ của chu trình bất ổn. Trục dùng đơn vị mô hình.                                   |
| Fig. 5, p. 1177     | Trục $x=\Re z$ theo $t$ trong khoảng 0–10. Nét đứt là QSE từ gần 0 đến 8. Nét liền bám lại ở (a) và thoát khỏi chế độ bám ở (b). Caption cho điều kiện đầu và hai nhãn tốc độ, xem §08 về scale.                                                                                                                                 |
| Fig. 6, p. 1178     | Không gian $(x_1,x_2,\lambda)$ với mặt $S_a\cup L\cup S_r$. Quỹ đạo rate cao đi ra theo hướng nhanh $x_1$ gần nếp gấp, trong khi case rate thấp tiếp tục trên phía hút. Hình dùng $N=1$ và $\varepsilon=0.01$.                                                                                                                            |
| Fig. 7, p. 1181     | Nhiệt độ (K) theo thời gian (năm), trajectory nét liền, $T_\pm$ nét đứt. Panel (a,b,c) xem 0–300 năm, khoảng 270–310 K. Panel (d) xem 0–800 năm, khoảng 150–300 K. Sự tồn tại của hai nhánh ở (b,c) và hợp nhánh ở (d) phân biệt các thiết lập.                                                                                       |
| Table 1, p. 1181    | $I_0=1366\,\mathrm{W\,m^{-2}}$, $\sigma=5.6704\times10^{-8}\,\mathrm{W\,m^{-2}\,K^{-4}}$, $e_{\mathrm{SA}}=0.62$, giá trị nhiệt dung $c=10^8$, cùng tham số baseline. Đơn vị nhiệt dung và cách áp dụng Eq. (4.3) cần kiểm tra như §08.                                                                                                         |
| Table 2, p. 1182    | Giá trị $(\mu,a_2,b_2,\nu)$ của các panel Fig. 7 và ràng buộc giữ $D$ không đổi cho R. Chi tiết scenario ở §05.5.                                                                                                                                                                                                                                      |
| Fig. 8, p. 1183     | Sơ đồ định tính theo $(d\lambda/dt,\lambda)$ khi ramp qua $\lambda\in[0,1]$. (a) B ở rate thấp có thể bị triệt tiêu khi rate cao. (b) R xuất hiện khi rate đủ cao. (c) B ở rate thấp, R ở rate cao và có khoảng rate trung gian ổn định. Các trục minh họa kịch bản, không cung cấp ngưỡng đã ước lượng cho hệ mục tiêu. |

### Quantitative Results

| Result                                      |                                                                                              Value | Unit                                                    | Conditions                                                                                                    | Source                                              |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------: | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| Saddle–node steady                         |                                                                        $\mu$ hoặc $\mu-y_0^2$ | Đơn vị rate mô hình                                | Theo hai miền điều kiện đầu nói trên                                                                  | Eq. (3.3), **Paper-reported**                 |
| Hopf steady, điểm BT                      |                                                               $(\lvert\omega\rvert,r)=(0.5,0.5)$ | Đơn vị mô hình                                     | Cặp trị riêng kép bằng 0 trong hệ co-moving                                                             | §3(b)(i), **Paper-reported**                 |
| Hopf steady, fold và Hopf                  |                                                                        $0.41230$ và $0.95197$ | Đơn vị rate mô hình                                | Lần lượt $\omega=0.25$ và $1.25$                                                                      | Tính từ Eqs. (3.6)–(3.9), notebook §3           |
| Hopf unsteady, ngưỡng                     |                                 $4.78$ trong caption. $4.77664$ theo peak speed trong notebook | Đơn vị tốc độ dịch chuyển mô hình             | $\Delta=8$, điều kiện đầu Fig. 5. Notebook dùng $\omega=+5$.                                        | Fig. 5 **Paper-reported** và notebook §3    |
| Fast–slow, drift đều                     |                                                                                        $r_c=0.5$ | Đơn vị rate mô hình                                | $N=1$, $\varepsilon\to0$. Quỹ đạo Fig. 6(a) có $\varepsilon=0.01$.                                  | Eq. (3.19), Fig. 6(a), **Paper-reported**     |
| Fast–slow, drift logarit                   | Khoảng $0.99$ bản in. $0.76641$ từ reduced system và $0.77046$ với $\varepsilon=0.01$ | Đơn vị rate mô hình                                | $N=1$, điều kiện đầu tại gốc. Notebook dùng ngưỡng $x_1=2$ kèm drift thoát cho hệ hữu hạn. | Eq. (3.23), Fig. 6(b) và notebook §3              |
| Khí hậu R, ngưỡng tốc độ             |                                                 $\approx0.185$ bản in. $0.18282$ từ notebook | $\mathrm{yr}^{-1}$                                    | Đường đi $D$ hằng. Notebook suy ra $\lambda(0)=10^{-8}$.                                             | Fig. 7(a,b), Table 2 và notebook §4               |
| Khí hậu B, fold và departure marker      |                         $\mu_c\simeq0.76144$, $t_c\simeq596.39$, crossing marker ở $637.05$ | $\mu_c$ vô thứ nguyên, thời gian tính bằng năm | Ramp Fig. 7(d). Marker là lần hạ qua nhiệt độ tại fold, sau fold khoảng $40.66$ năm.               | Notebook §4, suy từ Eqs. (4.1)–(4.3) và Table 2 |
| Khí hậu N, thời điểm chạm đáy hình |                                                  Khoảng $243$ từ hình, $186.42$ với seed 1 | Năm                                                    | Mốc 270 K, hai realization khác nhau                                                                        | Fig. 7(c) đọc từ hình, notebook §4             |

### Claim–Evidence Mapping

| Scientific claim                                                                      | Supporting evidence                                                                                             | Evidence type                                | Evidence origin                                                | Source location             |
| ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | -------------------------------------------- | -------------------------------------------------------------- | --------------------------- |
| Hệ ổn định tuyến tính vẫn có thể vượt vùng tracking khi QSE dịch chuyển | Công thức lag, chặn chuẩn, tipping radius                                                                   | Mathematical derivation                      | Original. Điều kiện drift biến thiên dùng đính chính. | §2, correction             |
| R-tipping có thể do thay đổi bifurcation structure của tracking state            | Phân tích co-moving ODE, equilibrium branches, Fig. 3 và Fig. 4                                              | Analytical result và numerical illustration | Original                                                       | §3(a,b)(i)                 |
| Fast departure gần fold có thể xảy ra khi frozen QSE vẫn ổn định              | Desingularized flow và full-system trajectories. Khẳng định toàn cục của frozen QSE ứng với $N\ge5$. | Analytical result và numerical simulation   | Original. Fig. 6 minh họa với $N=1$.                       | §3(c)                      |
| Có thể cô lập B-, N- và R-tipping trong một cấu trúc energy balance           | Thay đổi có kiểm soát ở Table 2, kết quả Fig. 7                                                         | Numerical simulation                         | Original, kế thừa mô hình từ refs. [4,5]                  | §4                         |
| EWS dựa trên slowing down đã được đề xuất cho một số B-tipping            | Bài dẫn các công trình về screening theo autocorrelation và giới hạn dự báo                          | Literature synthesis                         | Secondary                                                      | §1, §5, refs. [14,16–19] |
| Tăng rate có thể triệt tiêu, tạo ra hoặc cạnh tranh với B-tipping            | Ba sơ đồ vận hành giả định                                                                              | Conceptual illustration                      | Original schematic                                             | §5, Fig. 8                 |

### Scope of Mechanism Verification

Cơ chế co-moving và fold có căn cứ giải tích trong các hệ cụ thể. Episodic escape của Hopf pulse và ba kịch bản khí hậu được minh họa bằng mô phỏng. Fig. 7(c) không ước lượng xác suất thoát hay phân bố first-passage time. Fig. 8 không kiểm định một mô hình tương tác B–R cụ thể. Các mô phỏng đủ để đối chiếu cơ chế đã cấu hình và không xác định nguyên nhân của một chuỗi thời gian quan sát độc lập. (§§2–5)

## 07. Discussion and Authors' Limitations

- Tác giả xem B-, N- và R-tipping là các cơ chế có thể xuất hiện riêng hoặc kết hợp. Thay đổi rate có thể làm một bifurcation mất tác dụng đối với quỹ đạo quan sát hoặc dẫn đến R-tipping trước khi quỹ đạo đến vùng B-tipping. (§5, Fig. 8)
- Tipping radius hữu hiệu của hệ phi tuyến phụ thuộc hình học basin, phi tuyến và đường đi forcing. So sánh thang thời gian và tuyến tính hóa cung cấp trực giác, với phạm vi áp dụng cụ thể. (§2(b))
- Tác giả lưu ý N- và R-tipping có thể xảy ra khi ổn định cục bộ của frozen attractor giữ nguyên. Họ đề xuất tìm phương pháp dự báo R-tipping và xem xét local bifurcation trong hệ co-moving hoặc global heteroclinic connections. Bài chưa kiểm định các phương pháp dự báo này. (§5, pp. 1182–1183)

## 08. Critical Evaluation

**AI-generated interpretation và đối chiếu tái lập.** Các nhận định sau dựa trên bản in, correction và đầu ra notebook. Chỉ mục 1 dưới đây là đính chính chính thức.

1. **Tiêu chuẩn drift biến thiên (§2).** Dùng correction năm 2013 cho Eqs. (2.9)–(2.10) như §04. Ví dụ tính trực tiếp, với $M=-1$, $R=1$ và drift $10$ chỉ kéo dài $0.01$ đơn vị thời gian, lag cực đại là $10(1-e^{-0.01})\approx0.10$ khi khởi đầu khớp cân bằng. Một peak rate vượt ngưỡng steady có thể không kéo đủ lâu để gây tipping. Ví dụ này minh họa vì sao lịch sử drift có ý nghĩa. [Hobbs et al. (2013)](https://doi.org/10.1098/rsta.2013.0098)
2. **Đơn vị và hệ số của mô hình khí hậu (§4).** Bản in Eq. (4.3) đặt $c^{-1}$ ngoài $a$ trong khi định nghĩa $a=e_{\mathrm{SA}}\sigma/c$. Từ Eqs. (4.1)–(4.2) chỉ chia nhiệt dung một lần. Đơn vị areal heat capacity dùng trong tái lập là $\mathrm{J\,m^{-2}\,K^{-1}}$, tương đương $\mathrm{kg\,s^{-2}\,K^{-1}}$, với giá trị số $10^8$ từ Table 1. Chuyển drift từ giây sang năm và diễn giải $\nu$ là variance rate theo $\mathrm{K^2\,yr^{-1}}$ khi $T$ đo bằng K. Việc dùng thêm $c^{-1}$ giữ nguyên nghiệm cân bằng đại số nhưng thay đổi động lực thời gian và so sánh rate. [Notebook §4](../../Replication_Research/Ashwin_2012.ipynb)
3. **Forcing của Fig. 7(a,b).** Bản in và arXiv v5 ghi $\lambda(0)=10^6$, nằm ngoài miền nội suy $[0,1]$. Từ thời điểm giữa hai bình ổn của $T_\pm^2$ ở các đường nét đứt, notebook suy ra $\lambda(0)\approx10^{-8}$. Thử $10^{-6}$ làm cả hai rate đều thoát trong thiết lập này. Cố định $D$ cho $a_{2,\mathrm{final}}\simeq1.816823$, làm tròn về $1.8168$. Dùng trực tiếp endpoint in làm $D$ cuối cao hơn khoảng $2.61\%$. Nội suy tuyến tính độc lập cả $a_2,b_2$ tạo một đoạn $D<0$, làm kịch bản có bifurcation ngoài thiết kế R thuần. Ngưỡng tái lập $0.18282\,\mathrm{yr}^{-1}$ thấp hơn giá trị báo cáo khoảng $0.00218\,\mathrm{yr}^{-1}$. Sai khác này lớn hơn độ nhạy dung sai được kiểm tra trong notebook. Điều kiện triển khai gốc vẫn **To verify**. [Bản tác giả arXiv v5](https://arxiv.org/html/1103.0169v5#S4) · [Notebook §4](../../Replication_Research/Ashwin_2012.ipynb)
4. **Tham số của Fig. 5.** Theo Eq. (3.10), peak speed bằng $\Delta^2r/4$. Hai nhãn $4.76$ và $4.8$ phù hợp khi đọc là peak speeds, tương ứng hệ số ODE $0.2975$ và $0.3000$. Đọc theo nghĩa đen là hệ số ODE cho điểm giữa khoảng $t=0.30$, khác điểm giữa khoảng $4.74$ của hình. Tái lập dùng $\omega=+5$, suy từ trị tuyệt đối của frequency trong so sánh tuyến tính lân cận và hướng dịch chuyển ban đầu của $x$. Đổi dấu $\omega$ với điều kiện đầu giữ nguyên cho hai kết cục thoát trong kiểm tra. Với peak-speed convention, quỹ đạo (b) chạm mép dưới ở $t\approx5.976$ so với khoảng $5.974$ đọc từ PDF, dù midpoint của forcing ở (b) còn lệch khoảng $0.04$. Frequency chính xác của thí nghiệm gốc **To verify**. [Notebook §3](../../Replication_Research/Ashwin_2012_R_tipping.ipynb)
5. **Xấp xỉ của Fig. 6(b).** Đặt $p=P_N(1/2)$ và $q=P_N'(1/2)/2$. Từ Eqs. (3.21)–(3.22), Jacobian tại folded saddle trong thứ tự $(x_1,\lambda)$ là $\bigl(\begin{smallmatrix}-2q&-p\\-2p&0\end{smallmatrix}\bigr)$. Tangent ổn định có $d\lambda/dx_1=m=\sqrt{2+(q/p)^2}-q/p$. Vector $(m,1)^\mathsf T$ in trong bài không thỏa phương trình eigenvector với thứ tự tọa độ này. Dùng tangent đúng rồi ngoại suy về gốc cho khoảng $0.7210$. Tích phân stable manifold của chính reduced system cho khoảng $0.76641$ vì manifold cong. Full ODE với $\varepsilon=0.01$ cho khoảng $0.77046$ theo criterion của notebook. Cả $0.99$ báo cáo và các giá trị kiểm tra đều nằm giữa hai rate minh họa $0.7$ và $1$. [Notebook §3](../../Replication_Research/Ashwin_2012_R_tipping.ipynb)
6. **Phạm vi khái quát.** So sánh có kiểm soát và thông tin về hình học là điểm mạnh. Các normal forms có thể đi vào miền runaway ngoài ý nghĩa vật lý. Ví dụ fast–slow $N\ge5$ còn cho phép hiểu tipping như một fast excursion, sau đó có thể quay về gần QSE khi forcing chậm lại. Những hiện tượng như bifurcation delay, forcing trực tiếp lên observable, và stochastic escape có thể tạo các dấu hiệu gần giống nhau trong chuỗi thời gian. Việc xếp loại một sự kiện quan sát cần bằng chứng về input, trạng thái và động lực phục hồi. (§§1–5 và notebook §3)

## 09. Scientific and Methodological Insights

- **Chọn đúng hệ quy chiếu.** Vẽ đồng thời trajectory, frozen QSE và ngưỡng trong tọa độ có ý nghĩa. Bifurcation trong co-moving frame theo rate có diễn giải khác với bifurcation của frozen attractor theo mức forcing. (§3(a,b))
- **Cố định đường đi và thay thang thời gian.** Nếu đồng thời thay rate và hình học của đường đi, mất tracking có thể lẫn với thay đổi tồn tại của QSE. Ràng buộc $D$ hằng của Fig. 7 là ví dụ kiểm soát được confounding này. (§4, Table 2)
- **Định nghĩa endpoint theo câu hỏi.** Khoảnh khắc qua fold, lần đầu vượt frozen basin boundary và escape cuối cùng trả lời các câu hỏi khác nhau. Trong notebook Hopf pulse, quỹ đạo chậm vẫn có lúc $\lvert z-\lambda\rvert>1$ rồi bám lại. Đánh giá kết cục cần thời gian theo dõi phù hợp. (§3(b)(ii) và notebook §3)
- **So sánh lag với ngưỡng hình học.** Lag có thể tăng vì QSE di chuyển nhanh hơn, vì đường đi QSE nhạy theo forcing hoặc vì phục hồi chậm. Tách các đại lượng này trước khi diễn giải predictor dựa trên autocorrelation hoặc variance. (§2 và §5)

## 10. Relevance to My Research

**AI-generated interpretation.** Với hướng *Mechanistic Modeling and Early-Warning Indicators of Physiological State Transitions*, hai notebook là benchmark có cơ chế và ngưỡng đã biết để phát triển pipeline trước khi phân tích biomedical signals. Giá trị chuyển giao nằm ở thiết kế đối chứng và khái niệm tracking của latent state. Bài gốc chưa cung cấp bằng chứng sinh lý hay benchmark dự báo.

1. **Mô hình tiềm ẩn và phép đo.** Cho $dx=f(x,u(t))\,dt+G(x)\,dW_t$ và $y_k=h(x(t_k))+\eta_k$. Khi chỉ quan sát $y_k$, thay đổi của $h$, nhiễu đo, lấy mẫu và forcing ẩn có thể che trạng thái $x$. Kiểm tra identifiability bằng dữ liệu mô phỏng trước, chẳng hạn thay đổi tỷ lệ signal-to-noise và mức độ quan sát forcing.
2. **Câu hỏi ứng viên.** Khi cùng observable và cùng đường đi forcing, proxy của tracking lag hoặc khoảng cách đến ngưỡng có bổ sung giá trị dự báo cho autocorrelation và variance hay không. So sánh riêng B, N và R, đồng thời phân biệt critical level với critical rate. Một giai đoạn tiếp theo có thể xét các kịch bản kết hợp.
3. **Thiết kế đánh giá.** Giữ endpoint, hình dạng đường forcing và mô hình quan sát giữa các run khi quét rate. Dùng cả run tracking, B/N thuần và các bản có nhiễu đo. Tách dữ liệu theo trajectory hoặc đối tượng. Đánh giá phát hiện hiện tại và forecast trước sự kiện bằng precision–recall, false alarms và lead time so với mốc động lực, chỉ dùng dữ liệu có trước thời điểm dự báo.
4. **Dữ liệu và tính khả thi.** Benchmark mô phỏng khả thi từ hai notebook. Ứng dụng vào physiological state transitions cần time series đủ dài, marker độc lập của chuyển trạng thái, thông tin về forcing hoặc perturbation, và nhiều đoạn ổn định để ước lượng baseline. Nếu dữ liệu chỉ có một tín hiệu thụ động, giữ kết luận ở cấp phát hiện hoặc dự báo trong phạm vi kiểm định cho đến khi có thêm bằng chứng cơ chế.

## 11. Literature Connections

Các mục sau được xác minh thư mục từ References của bài hoặc hồ sơ được dẫn. Full text của từng công trình là **Not reviewed** trong lần này, ngoại trừ correction.

| Reference                                                                                                                                                                                             | Lý do đọc và tình trạng nguồn                                                                                                                                                                                                                                                                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Klaus Fraedrich (1979), *Catastrophes and resilience of a zero-dimensional climate system with ice-albedo and greenhouse feedback*                                                                  | Nguồn cấu trúc năng lượng, albedo và stability branches. Ref. [5], **Not reviewed**. [DOI](https://doi.org/10.1002/qj.49710544310)                                                                                                                                                                                                                                          |
| Alfonso Sutera (1981), *On stochastic perturbation and long-term climate behaviour*                                                                                                                 | Mô hình stochastic escape làm nền cho Fig. 7(c). Đọc để kiểm tra phân bố thời gian thoát và tính phụ thuộc của kết quả theo khoảng cách đến bifurcation. Ref. [4], **Not reviewed**. Dùng DOI hiển thị tại trang Wiley cho tiêu đề và ấn bản này. [Trang nhà xuất bản](https://rmets.onlinelibrary.wiley.com/doi/abs/10.1002/qj.49710745109) |
| Sebastian Wieczorek, Peter Ashwin, C. M. Luke và P. M. Cox (2011), *Excitability in ramped systems: the compost-bomb instability*                                                                  | Nền tảng cho folded-saddle geometry và phép xấp xỉ tiếp tuyến được §3(c) sử dụng. Ref. [20], **Not reviewed**. [DOI](https://doi.org/10.1098/rspa.2010.0485)                                                                                                                                                                                                         |
| Christian Kuehn (2011), *A mathematical framework for critical transitions: Bifurcations, fast–slow systems and stochastic dynamics*                                                               | Đối chiếu cách nhìn fast–slow và stochastic với phân loại của Ashwin et al. Ref. [15], **Not reviewed** trong lần này. [Hồ sơ knowledge base](../Review_Articles/Kuehn_2011_BifurcationsFastSlowStochasticDynamics.md)                                                                                                                                              |
| Vasilis Dakos, Marten Scheffer, Egbert H. van Nes, Victor Brovkin, Vladimir Petoukhov và Hermann Held (2008), *Slowing down as an early warning signal for abrupt climate change*                  | Phương pháp EWS dựa trên slowing down mà §1 và §5 đặt giới hạn áp dụng. Ref. [14], **Not reviewed**. [DOI](https://doi.org/10.1073/pnas.0802430105)                                                                                                                                                                                                                 |
| Peter D. Ditlevsen và Sigfus J. Johnsen (2010), *Tipping points: Early warning and wishful thinking*                                                                                               | Đối chiếu lập luận về giới hạn cảnh báo sớm khi noise-induced escape là một giả thuyết cạnh tranh. Ref. [16], **Not reviewed**. [DOI](https://doi.org/10.1029/2010GL044486)                                                                                                                                                                                        |
| Clare Hobbs, Peter Ashwin, Sebastian Wieczorek, Renato Vitolo và Peter Cox (2013), *Tipping points in open systems: bifurcation, noise-included and rate-dependent examples in the climate system* | Correction đã đọc trực tiếp ở PDF 20–21. Dùng cùng §2 của bản xuất bản. Khác biệt “noise-included” là title in của correction. [DOI](https://doi.org/10.1098/rsta.2013.0098)                                                                                                                                                                                        |

## 12. Future Investigation

- **Tác giả đề xuất:** nghiên cứu các cơ chế phối hợp, tìm early-warning approaches dành cho R-tipping và đánh giá vai trò của heteroclinic connections trong hệ mở rộng. Khả năng chuyển phương pháp từ B-tipping sang co-moving bifurcation được nêu ở dạng giả thuyết. (§5 và §3(b)(ii))
- **AI-generated đề xuất:** dùng trực tiếp mô hình tuyến tính đã sửa để so sánh các forcing profile có cùng maximum rate và khác độ dài hoặc hướng, sau đó kiểm tra bằng Hopf unsteady và energy-balance model. Quét thêm nhiễu để ước lượng xác suất thoát cùng censoring, thay vì dùng một realization để đại diện cho N-tipping.
- **To verify:** cấu hình số gốc của Figs. 5–7, đặc biệt $\omega$ của Fig. 5, giá trị $\lambda(0)$ của Fig. 7 và cách tìm ngưỡng khí hậu gốc. **To revisit:** kết nối heteroclinic cho trạng thái khởi tạo từ quá khứ xa, và các phép xấp xỉ folded-saddle khi điều kiện đầu xa fold.

## 13. Systematic Data Extraction

| Extraction field                | Extracted information                                                                                                                                               | Source location                                 |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| Article type                    | Original research, theoretical và computational.                                                                                                                   | §§2–4                                        |
| Study design                    | Phân tích các mô hình động lực và thí nghiệm số có đối chứng theo forcing.                                                                          | §§2–4                                        |
| Research problem                | Khi nào hệ mở mất tracking dù frozen attractor vẫn ổn định.                                                                                                | §§1–2                                        |
| Research objectives             | Thiết lập tiêu chuẩn R-tipping và minh họa B-, N-, R-tipping độc lập.                                                                                      | Abstract, §§1–4                              |
| Application domain              | Lý thuyết hệ mở và climate dynamics.                                                                                                                           | §1, §4                                        |
| Investigated phenomenon         | Rời lân cận attractor, mất tracking và fast excursion.                                                                                                         | §§1–4                                        |
| Tipping mechanism               | B, N, R được cô lập. B–R được thảo luận định tính.                                                                                                    | Fig. 7, Fig. 8                                  |
| Mechanism identification status | Kiểm tra giải tích và bằng mô phỏng trong mô hình. Chưa định danh cho dữ liệu quan sát.                                                              | §§2–5                                        |
| Theoretical framework           | Frozen QSE, lag, tipping radius, hệ co-moving và fast–slow geometry.                                                                                             | §§1–3                                        |
| Dynamical model                 | Linear, saddle–node, Hopf, fast–slow và Sutera–Fraedrich.                                                                                                       | Eqs. (2.1), (3.1)–(3.23), (4.1)–(4.4)         |
| Model origin                    | Normal forms và fast–slow illustration của bài. Energy balance từ Fraedrich và phiên bản stochastic từ Sutera.                                             | §3, §4, refs. [4,5,20]                        |
| Model modifications             | Dịch chuyển QSE, steady/logistic/logarithmic forcing hoặc thay $\mu$ và mức noise.                                                                           | §§2–4, Table 2                               |
| State variables                 | $x$, $z=x+iy$, $(x_1,x_2)$, $T$ tùy mô hình. $\lambda$ là input hoặc biến bổ sung trong hệ mở rộng.                                             | Eqs. (1.1), (3.1), (3.4), (3.12)–(3.13), (4.1) |
| Observable variables            | Trạng thái mô phỏng và forcing. Fig. 5 hiển thị $\Re z$, Fig. 7 hiển thị $T$.                                                                          | Figs. 1, 3–7                                   |
| Attractor type                  | QSE hút. Invariant line hút hoặc co-moving equilibrium biểu diễn tracking trong một số ví dụ.                                                              | §§2–4                                        |
| Control parameters              | $r$, $\mu$, $\omega$, $\Delta$, $\varepsilon$, $N$, $a_2$, $b_2$, $\nu$ tùy scenario.                                                            | §3, §4, Tables 1–2                           |
| External forcing                | Constant drift, logistic shift, logarithmic shift, ramp insolation hoặc điều kiện cố định.                                                                   | Eqs. (3.2), (3.10), (3.14), (3.20), Table 2     |
| Stochastic noise                | Wiener cộng tính trong climate N-case. Các so sánh R và B chính là tất định.                                                                              | Eq. (4.4), Table 2                              |
| Transition definition           | Rời vùng tracking. B, N và R phân loại theo nguyên nhân động lực.                                                                                         | §1, §2, §4                                   |
| Transition criterion            | Lag đạt $R$, vượt ngưỡng động lực, mất QSE hoặc thoát khỏi basin tùy mô hình.                                                                     | §2, Fig. 3–7, §05.6 của hồ sơ             |
| Analysis methodology            | Variation of constants, bifurcation analysis, desingularization và tích phân ODE/SDE.                                                                            | §§2–4, correction                            |
| EWS / Predictors                | Thảo luận critical slowing down từ tài liệu. Không xây dựng và kiểm định predictor riêng.                                                              | §1, §5                                        |
| Validation strategy             | Đối chiếu giải tích, phase portraits và mô phỏng có kiểm soát. Không có validation quan sát.                                                          | §§2–4                                        |
| Evidence type                   | Mathematical derivation, analytical result, numerical simulation và literature synthesis.                                                                          | §§1–5                                        |
| Evidence origin                 | Kết quả mô hình chủ yếu original. Dẫn chứng về khí hậu, mô hình nền và EWS có secondary evidence.                                                   | §§1–5, References                            |
| Main scientific findings        | R-tipping có thể xuất hiện khi QSE đóng băng còn ổn định. Ba cơ chế có thể được cô lập trong một mô hình khí hậu.                          | §§3–4                                        |
| Main quantitative results       | Eq. (3.3), Eq. (3.9), Fig. 5 $\rho_c=4.78$, Eq. (3.19), Eq. (3.23) khoảng $0.99$ và Fig. 7 $r_c\approx0.185\,\mathrm{yr}^{-1}$. So sánh tái lập ở §06. | §§3–4, Figs. 3–7                            |
| Authors' limitations            | Effective tipping radius phụ thuộc hệ. EWS cho N và R chưa được thiết lập trong bài.                                                                     | §2(b), §5                                     |
| Alternative explanations        | Bifurcation, stochastic escape và loss of tracking có thể cùng tác động ở hệ thực. Ví dụ tách chúng trong thiết lập kiểm soát.                    | §1, §§4–5                                   |
| Author-identified research gaps | Tipping do cơ chế kết hợp, EWS cho R-tipping, ngưỡng qua heteroclinic connections.                                                                            | §3(b)(ii), §5                                 |
| Code availability               | Mã của tác giả **Not reported** trong PDF đã kiểm tra. Hai notebook nội bộ có sẵn.                                                                 | §§3–4, §05.11 của hồ sơ                  |
| Data availability               | **Not applicable** cho dataset quan sát. Tệp trajectory gốc **Not reported**.                                                                        | §§3–4, Figs. 3–7                            |
| Reproduction status             | Đã chạy tái lập §§3–4. Các khác biệt về Fig. 5–7 và ngưỡng số điều kiện hóa được ghi tại §08.                                             | Hai notebook nội bộ, §05.11                  |
| Research relevance              | Benchmark về mechanistic modeling và EWS phụ thuộc cơ chế, với ứng dụng sinh lý ở cấp giả thuyết.                                                     | §§1–5 và §10 của hồ sơ                  |

## 14. Personal Research Notes

Awaiting personal research notes.

## Revision History

- **2026-12-07** — Tạo hồ sơ. Đối chiếu bản xuất bản, correction năm 2013, metadata số tạp chí và kết quả đã chạy trong hai notebook tái lập. Ghi riêng các điểm cần xác minh trong Figs. 5–7.
