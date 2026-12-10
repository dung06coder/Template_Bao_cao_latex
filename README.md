# Template Báo cáo LaTeX (Chuẩn HUST)

Kho lưu trữ khung mẫu (template) LaTeX phục vụ soạn thảo báo cáo bài tập lớn, đồ án môn học theo định dạng Đại học Bách khoa Hà Nội (khổ A4, font Times New Roman `mathptmx`, cỡ chữ 13pt, lề `top=2.5cm, bottom=2.5cm, left=3cm, right=2cm`, hỗ trợ đầy đủ tiếng Việt).

---

## 1. Cấu trúc thư mục

```text
.
├── DoAn.tex                         # File gốc điều phối toàn bộ báo cáo (chỉ cần Build file này)
├── Bia.tex                          # Trang bìa chính
├── Bia_lot.tex                      # Trang bìa lót (tùy chọn)
├── LoiNoiDau.tex                    # Lời nói đầu (tùy chọn)
├── PhanCong.tex                     # Bảng phân công công việc nhóm
├── Tu_viet_tat.tex                  # Danh mục từ viết tắt (glossaries)
├── Danh_sach_tai_lieu_tham_khao.bib # Kho tài liệu tham khảo (BibLaTeX / Biber - chuẩn IEEE)
├── hust_logo.png                    # Logo trường dùng cho trang bìa
├── Chuong/                          # Nội dung tách lẻ từng chương (dùng gói subfiles)
│   ├── chuong1.tex
│   ├── chuong2.tex
│   ├── ...
│   └── chuong6.tex
├── Hinhve/                          # Chứa toàn bộ ảnh/biểu đồ của báo cáo
└── .gitignore                       # Chặn tự động file rác biên dịch LaTeX (.aux, .log, .pdf...)
```

---

## 2. Quy trình Git khi làm báo cáo môn mới

> **Nguyên tắc vàng:** Nhánh `main` **chỉ lưu khung mẫu chuẩn**. Không merge ngược báo cáo của từng môn vào `main`.

### A. Bắt đầu một báo cáo môn mới

```bash
git checkout main
git pull origin main
git checkout -b bao-cao/<ma-mon-ten-de-tai>
```

Ví dụ: `git checkout -b bao-cao/it3190-youtube-sentiment`

### B. Lưu tiến độ và đẩy báo cáo lên nhánh riêng

```bash
git add .
git commit -m "feat(it3190): hoan thien chuong 1-4 va chen bieu do"
git push -u origin bao-cao/<ma-mon-ten-de-tai>
```

_(Nếu muốn lưu kèm file PDF thành phẩm lên nhánh riêng dù `.gitignore` đang chặn `_.pdf`, chạy `git add -f DoAn.pdf` trước khi commit.)\*

### C. Khi muốn nâng cấp chính khung mẫu chung (font, căn lề, header...)

```bash
git checkout main
# ... chỉnh sửa DoAn.tex / Bia.tex ...
git add .
git commit -m "chore: cap nhat khung mau LaTeX"
git push origin main
```

---

## 3. Cấu hình nhanh cho môn học mới

Mở **`DoAn.tex`** và sửa **4 dòng biến** ở ngay đầu file — toàn bộ Header đầu trang và thông tin PDF sẽ tự động đồng bộ:

```latex
\newcommand{\SUBJECT}{IT3190 --- Nhập môn Học máy và Khai phá dữ liệu}
\newcommand{\SEMESTER}{2026.1}
\newcommand{\TITLE}{BÁO CÁO BÀI TẬP LỚN}
\newcommand{\AUTHOR}{NGUYỄN ĐÌNH DŨNG}
```

- **Bật / tắt các trang mở đầu:** Trong `DoAn.tex`, bỏ hoặc thêm dấu `%` trước các dòng `\subfile{Bia_lot}`, `\subfile{LoiNoiDau}`, `\subfile{PhanCong}`.
- **Cập nhật thông tin đề tài & thành viên:** Chỉnh sửa trực tiếp trong `Bia.tex` và `PhanCong.tex`.

---

## 4. Cách biên dịch ra PDF

### Cách 1: Biên dịch trên máy tính (Windows MiKTeX / TeX Live + VS Code)

Mở Terminal ngay tại thư mục gốc của repo và chạy:

```powershell
# Biên dịch cơ bản (chạy 2 lần để cập nhật đủ Mục lục và số trang)
pdflatex -interaction=nonstopmode DoAn.tex
pdflatex -interaction=nonstopmode DoAn.tex
```

Nếu báo cáo có sử dụng **Tài liệu tham khảo (`\cite{...}`)**, chạy đủ 4 bước sau:

```powershell
pdflatex -interaction=nonstopmode DoAn.tex
biber DoAn
pdflatex -interaction=nonstopmode DoAn.tex
pdflatex -interaction=nonstopmode DoAn.tex
```

Mở xem kết quả trên Windows:

```powershell
start DoAn.pdf
```

### Cách 2: Biên dịch trực tuyến trên Overleaf

1. Nén thư mục (hoặc liên kết trực tiếp repo GitHub với Overleaf).
2. Vào **Menu → Compiler** chọn **`pdfLaTeX`** và **Main document** chọn **`DoAn.tex`**.
3. Bấm **Recompile**.

---

## 5. Hướng dẫn sử dụng các chức năng soạn thảo

### 5.1. Thêm, bớt hoặc đổi tên chương

1. Tạo file mới trong thư mục `Chuong/`, ví dụ `Chuong/chuong7.tex`, theo đúng cấu trúc `subfiles`:

   ```latex
   \documentclass[../DoAn.tex]{subfiles}
   \begin{document}

   \chapter{TÊN CHƯƠNG 7}
   \label{chap:7}

   \section{Mục lớn 7.1}
   Nội dung mục lớn...

   \subsection{Mục nhỏ 7.1.1}
   Nội dung mục nhỏ...

   \subsubsection{Tiểu mục a}
   Nội dung chi tiết...

   \end{document}
   ```

2. Mở `DoAn.tex`, thêm dòng sau vào khu vực danh sách chương (hoặc xóa/đặt dấu `%` trước chương không dùng):
   ```latex
   \subfile{Chuong/chuong7}
   ```
3. Tham chiếu chéo sang chương khác trong văn bản: `như trình bày ở Chương~\ref{chap:7}`.

---

### 5.2. Chèn hình ảnh

Đặt tất cả file ảnh (`.png`, `.jpg`, `.pdf`) vào thư mục **`Hinhve/`**. Vì `DoAn.tex` đã cấu hình sẵn `\graphicspath{{Hinhve/}{../Hinhve/}}`, bạn chỉ cần ghi **tên file ảnh** (không cần ghi đường dẫn `Hinhve/`).

#### A. Chèn 1 ảnh đơn (cố định đúng vị trí bằng `[H]`)

```latex
\begin{figure}[H]
    \centering
    \includegraphics[width=0.8\textwidth]{ten_anh.png}
    \caption{Mô tả ngắn gọn nội dung hình ảnh}
    \label{fig:ten_hinh}
\end{figure}
```

Trích dẫn hình trong văn bản: `Kết quả được minh họa tại Hình~\ref{fig:ten_hinh}.`

#### B. Chèn 2 ảnh đặt cạnh nhau (dùng gói `subcaption`)

```latex
\begin{figure}[H]
    \centering
    \begin{subfigure}[b]{0.48\textwidth}
        \centering
        \includegraphics[width=\textwidth]{anh_trai.png}
        \caption{Biểu đồ bên trái}
        \label{fig:trai}
    \end{subfigure}
    \hfill
    \begin{subfigure}[b]{0.48\textwidth}
        \centering
        \includegraphics[width=\textwidth]{anh_phai.png}
        \caption{Biểu đồ bên phải}
        \label{fig:phai}
    \end{subfigure}
    \caption{So sánh trực quan hai kết quả thực nghiệm}
    \label{fig:so_sanh_2_anh}
\end{figure}
```

---

### 5.3. Chèn bảng biểu

#### A. Bảng chuẩn học thuật (dùng gói `booktabs`)

Ký hiệu căn lề cột: `l` (trái), `c` (giữa), `r` (phải), `p{5cm}` (tự xuống dòng theo độ rộng cố định).

```latex
\begin{table}[H]
    \centering
    \caption{So sánh hiệu năng giữa các mô hình trên tập kiểm thử}
    \label{tab:so_sanh_mo_hinh}
    \begin{tabular}{lccc}
        \toprule
        \textbf{Mô hình} & \textbf{Accuracy} & \textbf{Macro-F1} & \textbf{Thời gian train} \\
        \midrule
        TF-IDF + SVM & 72,10\% & 72,08\% & 28,43s \\
        PhoBERT-v2   & \textbf{77,42\%} & \textbf{77,31\%} & $\sim$12 phút \\
        \bottomrule
    \end{tabular}
\end{table}
```

Trích dẫn bảng: `Số liệu chi tiết được trình bày ở Bảng~\ref{tab:so_sanh_mo_hinh}.`

#### B. Bảng có gộp cột (`\multicolumn`) và gộp hàng (`\multirow`)

```latex
\begin{table}[H]
    \centering
    \caption{Bảng mẫu gộp hàng và gộp cột}
    \label{tab:gop_o}
    \begin{tabular}{|l|c|c|c|}
        \hline
        \multirow{2}{*}{\textbf{Mô hình}} & \multicolumn{3}{c|}{\textbf{F1-score từng lớp (\%)}} \\
        \cline{2-4}
         & \textbf{Negative} & \textbf{Neutral} & \textbf{Positive} \\
        \hline
        SVM        & 71,17 & 70,25 & 74,84 \\
        PhoBERT-v2 & 78,13 & 72,87 & 80,92 \\
        \hline
    \end{tabular}
\end{table}
```

#### C. Bảng rất rộng — xoay ngang trang giấy (dùng gói `pdflscape` & `capt-of`)

```latex
\begin{landscape}
    \centering
    \captionof{table}{Bảng thống kê chi tiết nhiều cột}
    \label{tab:bang_ngang}
    \begin{tabular}{lcccccc}
        \toprule
        \textbf{Cột 1} & \textbf{Cột 2} & \textbf{Cột 3} & \textbf{Cột 4} & \textbf{Cột 5} & \textbf{Cột 6} & \textbf{Cột 7} \\
        \midrule
        Mẫu 1 & A & B & C & D & E & F \\
        \bottomrule
    \end{tabular}
\end{landscape}
```

---

### 5.4. Viết công thức toán học

- **Công thức nằm cùng dòng (inline):** đặt trong `$ ... $`, ví dụ: `Với $\epsilon = 0.05$, hàm mất mát giảm dần.`
- **Công thức tách dòng có đánh số tự động:**
  ```latex
  \begin{equation}
      \text{Macro-F1} = \frac{1}{K} \sum_{k=1}^{K} \frac{2 \cdot \text{Precision}_k \cdot \text{Recall}_k}{\text{Precision}_k + \text{Recall}_k}
      \label{eq:macro_f1}
  \end{equation}
  ```
  Tham chiếu công thức: `theo Công thức~\eqref{eq:macro_f1}.`
- **Chuỗi công thức nhiều dòng căn thẳng dấu `=`:**
  ```latex
  \begin{align}
      \text{Attention}(Q, K, V) &= \text{softmax}\left(\frac{Q K^\top}{\sqrt{d_k}}\right) V \\
      y^{\text{LS}}_k &= (1 - \epsilon) y_k + \frac{\epsilon}{K}
  \end{align}
  ```

---

### 5.5. Danh sách gạch đầu dòng & đánh số

```latex
% Danh sách gạch đầu dòng
\begin{itemize}[leftmargin=1.5em]
    \item \textbf{Ý thứ nhất:} Nội dung chi tiết.
    \item \textbf{Ý thứ hai:} Nội dung chi tiết.
\end{itemize}

% Danh sách đánh số thứ tự
\begin{enumerate}[leftmargin=1.5em]
    \item Bước 1: Chuẩn hóa dữ liệu.
    \item Bước 2: Huấn luyện và đánh giá mô hình.
\end{enumerate}
```

---

### 5.6. Chèn mã nguồn (Code) và Giả mã thuật toán (Algorithm)

#### A. Chèn khối code (dùng gói `listings`)

```latex
\begin{lstlisting}[language=Python, frame=single, basicstyle=\ttfamily\small, breaklines=true, caption={Ví dụ tiền xử lý văn bản}]
def clean_text(text: str) -> str:
    return text.strip().lower()
\end{lstlisting}
```

#### B. Chèn giả mã thuật toán (dùng gói `algorithm2e`)

```latex
\begin{algorithm}[H]
    \caption{Quy trình huấn luyện và chọn checkpoint tốt nhất}
    \KwIn{Tập huấn luyện $D_{train}$, số epoch $E$}
    \KwOut{Mô hình tối ưu $\theta^*$}
    Khởi tạo $best\_f1 \leftarrow 0$\;
    \For{$e = 1$ \KwTo $E$}{
        Cập nhật trọng số $\theta$ trên $D_{train}$\;
        Tính $val\_f1$ trên tập kiểm định\;
        \If{$val\_f1 > best\_f1$}{
            $best\_f1 \leftarrow val\_f1$\;
            Lưu $\theta^* \leftarrow \theta$\;
        }
    }
    \Return{$\theta^*$}\;
\end{algorithm}
```

---

### 5.7. Trích dẫn Tài liệu tham khảo (BibLaTeX + Biber)

1. Mở **`Danh_sach_tai_lieu_tham_khao.bib`** và thêm mục tài liệu theo chuẩn BibTeX:
   ```bibtex
   @inproceedings{nguyen2020phobert,
     title     = {PhoBERT: Pre-trained language models for Vietnamese},
     author    = {Nguyen, Dat Quoc and Nguyen, Anh Tuan},
     booktitle = {Findings of EMNLP 2020},
     pages     = {1037--1042},
     year      = {2020}
   }
   ```
2. Trong nội dung chương, trích dẫn bằng lệnh `\cite{nguyen2020phobert}`.
3. Mở `DoAn.tex`, bỏ dấu `%` ở 3 dòng cuối trước `\end{document}`:
   ```latex
   \newpage
   \nocite{*}
   \printbibliography[heading=bibintoc, title={TÀI LIỆU THAM KHẢO}]
   ```
4. Biên dịch đủ 4 lệnh: `pdflatex DoAn` $\rightarrow$ `biber DoAn` $\rightarrow$ `pdflatex DoAn` $\rightarrow$ `pdflatex DoAn`.

---

### 5.8. Thêm Phụ lục và Từ viết tắt

- **Thêm Phụ lục:** Đặt đoạn sau vào cuối `DoAn.tex` (trước `\end{document}`):
  ```latex
  \appendix
  \subfile{Chuong/phu_luc_a}
  ```
- **Từ viết tắt:** Định nghĩa trong `Tu_viet_tat.tex` bằng `\newacronym{svm}{SVM}{Support Vector Machine}`, sau đó gọi trong văn bản bằng `\gls{svm}` (lần đầu hiện đầy đủ, các lần sau tự rút gọn).

---

## 6. Xử lý nhanh các lỗi thường gặp

| Hiện tượng / Lỗi                                                           | Nguyên nhân                                                              | Cách khắc phục                                                                                                      |
| :------------------------------------------------------------------------- | :----------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------ |
| Mục lục trắng hoặc hiện `??` ở `\ref{...}`                                 | Mới chạy `pdflatex` 1 lần                                                | Chạy `pdflatex DoAn.tex` thêm 1 lần nữa để cập nhật tệp `.toc` và `.aux`                                            |
| Lỗi `Unicode character (U+FEFF)` / `Missing \begin{document}` trên Windows | File `.tex` bị lưu ở dạng UTF-8 có BOM (hay gặp khi tạo bằng PowerShell) | Trong VS Code bấm vào góc dưới bên phải chọn **UTF-8 with BOM → Save with Encoding → UTF-8**                        |
| Nút Build mặc định của VS Code (`latexmk`) báo lỗi thiếu Perl              | MiKTeX trên Windows chưa cài Strawberry Perl                             | Chạy trực tiếp `pdflatex -interaction=nonstopmode DoAn.tex` trong Terminal hoặc đổi recipe mặc định sang `pdflatex` |
| Lỗi `File 'ten_anh.png' not found`                                         | Ảnh đặt sai thư mục hoặc gõ sai hoa/thường tên file                      | Đảm bảo ảnh nằm trong `Hinhve/` và tên file không chứa dấu tiếng Việt hoặc khoảng trắng                             |
| Trích dẫn hiện `[key]` đậm thay vì `[1]`                                   | Chưa chạy bước `biber`                                                   | Chạy lại đủ chuỗi: `pdflatex` → `biber DoAn` → `pdflatex` → `pdflatex`                                              |
