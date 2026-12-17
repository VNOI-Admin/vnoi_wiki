---
title: Quy hoạch động thứ tự từ điển
description: 
published: true
date: 2026-12-17T08:01:32.498Z
tags: 
editor: markdown
dateCreated: 2026-12-14T14:42:25.626Z
---

# Quy hoạch động thứ tự từ điển

Tác giả:
- Nguyễn Viết Tưởng - Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM.

Reviewer:
- Phạm Vũ Phương - Trường Đại học Bách khoa Hà Nội.
- Hồ Văn Thế - Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM.
- Nguyễn Tấn Minh - Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM.
- Nguyễn Tấn Minh - The Chinese University of Hong Kong.

## Giới thiệu

Trong bài viết này, chúng ta sẽ cùng tìm hiểu về *Quy hoạch động thứ tự từ điển* qua hai dạng bài toán chính. 
Xét một tập các trạng thái thỏa mãn một điều kiện nào đó:
- ***Ranking:*** Cho một trạng thái, xác định thứ hạng của nó trong thứ tự từ điển.
- ***Un-ranking:*** Cho số nguyên $k$, tìm trạng thái đứng thứ $k$ trong thứ tự từ điển.

:::spoiler **Khái niệm thứ tự từ điển**
Quy tắc sắp xếp theo thứ tự từ điển tương tự như khi chúng ta tra từ trong từ điển.

Cho hai xâu $s$ và $t$, ta có:

- $s = t$ nếu hai xâu có cùng độ dài và mọi ký tự ở vị trí tương ứng đều bằng nhau.
- $s < t$ nếu xảy ra một trong hai trường hợp sau:
  - Xâu $s$ là tiền tố của xâu $t$ và có độ dài ngắn hơn.
  - Tồn tại vị trí khác nhau đầu tiên $i$ sao cho $s[i] < t[i]$.
 
  
Ví dụ:

- $\texttt{"VNOIwiki"} = \texttt{"VNOIwiki"}$, hai xâu giống nhau.
- $\texttt{"xinchaocacban"} < \texttt{"xinchaomn"}$, ký tự khác nhau đầu tiên nằm ở vị trí thứ $8$, với $\texttt{'c'} < \texttt{'m'}$.
- $\texttt{"xin"} < \texttt{"xinchao"}$, $\texttt{"xin"}$ là tiền tố của $\texttt{"xinchao"}$ và có độ dài ngắn hơn.
- $\{\texttt{"bdef"}, \texttt{"ac"}, \texttt{"b"}, \texttt{"abcd"}, \texttt{"ab"}\}$ sắp xếp theo thứ tự từ điển: $\texttt{"ab"}$ $<$ $\texttt{"abcd"}$ $<$ $\texttt{"ac"}$ $<$ $\texttt{"b"}$ $<$ $\texttt{"bdef"}$.
:::

## Bài toán mở đầu

### Đề bài: Hoán vị thứ k

Cho xâu $A$ gồm $n$ chữ cái đầu tiên trong bảng chữ cái Latin ($a, b, c, \ldots$). Xét dãy các hoán vị của $A$ được sắp xếp theo thứ tự từ điển và đánh số từ $1$ trở đi.

Yêu cầu bài toán:
1. Cho một xâu hoán vị $P$ của $A$, tìm thứ hạng của hoán vị đó.
2. Cho số nguyên dương $k$, tìm xâu hoán vị có thứ hạng $k$.

#### Giới hạn

- $n \le 20$
- $1 \le k \le n!$

#### Vi dụ

Với $n=3$, ta có dãy $3!=6$ hoán vị được sắp xếp theo thứ tự từ điển như sau:

<div align="center">

| STT | Hoán vị |
| :---: | :---: |
| 1 | $\texttt{"abc"}$ |
| 2 | $\texttt{"acb"}$ |
| 3 | $\texttt{"bac"}$ |
| 4 | $\texttt{"bca"}$ |
| 5 | $\texttt{"cab"}$ |
| 6 | $\texttt{"cba"}$ |

</div>
---

Hoán vị thứ $4$ theo thứ tự từ điển là $\texttt{"bca"}$.

### Thuật toán ngây thơ
Một cách tiếp cận đơn giản là sử dụng đệ quy (backtracking) để sinh tất cả các hoán vị của xâu $A$ theo thứ tự từ điển.

**Ghi chú:** Trong bài toán này, mình sẽ cài đặt xâu hoán vị bằng một mảng kiểu `char[]` đánh số từ $1$ đến $n$.

```cpp=
int n, cnt = 0;
char cur[20+5]; // Xâu hoán vị đang được điền
bool used[26+5];

void backtrack(int i) {
    if (i > n) { // đã điền đủ n ký tự
        ++cnt;   // cur là hoán vị thứ cnt
        // Yêu cầu 1: nếu cur == P thì thứ hạng của P là cnt
        // Yêu cầu 2: nếu cnt == k thì cur là hoán vị thứ k cần tìm
        return;
    }
    for (char ch = 'a'; ch < 'a'+n; ++ch)
        if (!used[ch-'a']) {
            used[ch-'a'] = true;
            cur[i] = ch;
            backtrack(i+1);
            used[ch-'a'] = false;
        }
    return;
}
```
> Độ phức tạp: $\mathcal{O}(n!)$.

:::spoiler **Phân tích**
-  Tại mỗi tầng của đệ quy `backtrack(int i)`, phần tiền tố từ $1$ tới $i-1$ của xâu hoán vị $\texttt{cur}$ đã được cố định. 
-  Trong nhóm các hoán vị có chung tiền tố từ $1$ đến $i-1$, vị trí ký tự đầu tiên mà chúng có thể khác nhau là $i$. 
-  Ở vị trí $i$, ta lần lượt thử chọn những ký tự cho $\texttt{cur}[i]$ theo thứ tự tăng dần. Với mỗi ký tự được thử chọn, thuật toán sinh hết các hoán vị có tiền tố tương ứng trước khi thử chọn ký tự tiếp theo. 
-  Do đó, các hoán vị được thử với ký tự nhỏ hơn trước sẽ luôn được liệt kê trước những hoán vị với ký tự được thử lớn hơn. Đảm bảo các hoán vị được liệt kê tăng dần theo thứ tự từ điển.
<!-- -  Ví dụ, với tiền tố $\text{bdc???}$, thuật toán sẽ liệt hết các hoán vị bắt đầu bằng $\text{bdca??}$ trước khi chuyển sang các hoán vị bắt đầu bằng $\text{bdce??}$. -->
:::

Ta có thể biểu diễn quá trình sinh các hoán vị bằng một *cây đệ quy*.
- Mỗi nút tương ứng với phần tiền tố đã được cố định, mỗi nhánh tương ứng với một lựa chọn cho ký tự tiếp theo.
- Dấu $\texttt{?}$ dùng để biểu diễn cho những ký tự chưa được điền.

Giả sử với $n=3$:

<!-- ![Untitled Diagram-Page-3.drawio (1)](https://hackmd.io/_uploads/S1G2IptJXl.svg) -->
<!-- ![Untitled Diagram-Page-3.drawio (2)](https://hackmd.io/_uploads/H1zyD8-xQl.svg) -->

<div align="center">
  <img src="https://hackmd.io/_uploads/H1zyD8-xQl.svg" width="100%">
</div>
<!-- ![Untitled Diagram-Page-3.drawio](https://hackmd.io/_uploads/SJMX3XieRGe.svg) -->


<br>

<!-- :::success -->
**Nhận xét:** Các hoán vị có chung một tiền tố sẽ nằm liên tiếp nhau trong thứ tự từ điển. Ví dụ: với tiền tố bắt đầu bằng $\texttt{a??}$, các hoán vị bắt đầu bằng $\texttt{ab?}$ sẽ được liệt kê trước các hoán vị bắt đầu bằng $\texttt{ac?}$.
<!-- ::: -->
<!-- > **Nhận xét:** Các hoán vị có chung một tiền tố sẽ nằm liên tiếp nhau trong thứ tự từ điển. Ví dụ: với tiền tố bắt đầu bằng $\texttt{a??}$, các hoán vị bắt đầu bằng $\texttt{ab?}$ sẽ được liệt trước các hoán vị bắt đầu bằng $\texttt{ac?}$. -->

Sau khi điền đủ $n$ ký tự, mỗi nút lá tương ứng với một hoán vị hoàn chỉnh. 
Ta đánh số các hoán vị từ $1$ đến $n!$ theo chiều từ trái sang phải. Như vậy:
<!-- >Thứ hạng của hoán vị = số nút lá nằm bên trái nó + 1. -->
:::success
Thứ hạng của hoán vị $=$ số nút lá nằm bên trái nó $+$ $1$.
:::

Với $n=12$ thì số hoán vị cần phải liệt kê đã lên đến $12! \approx 5 \times 10^{8}$. Còn với $n=20$ thì việc liệt kê hết các hoán vị gần như là điều không thể!

## Quy hoạch động thứ tự từ điển

<!-- Nhận xét rằng, các hoán vị có chung một tiền tố sẽ nằm liên tiếp nhau trong thứ tự từ điển. -->

### Ý tưởng chính

Thay vì phải duyệt hết tất cả các trạng thái hoán vị, ta có thể tính trước số trạng thái ứng với mỗi nhánh tiền tố. Từ đó bỏ qua những nhánh không chứa đáp án và chỉ đi theo một đường duy nhất từ gốc đến lá.
<!-- ![image](https://hackmd.io/_uploads/By9tlz55fx.png) -->

Trong xuyên suốt bài viết này, mình sẽ định nghĩa:
:::info
Gọi $\texttt{DP}(\texttt{prefix})$ là số lượng trạng thái có tiền tố $\texttt{prefix}$. Hay nói cách khác, $\texttt{DP}(\texttt{prefix})$ chính là số lá trong cây con của nút $\texttt{prefix}$.
:::

Với bài toán mở đầu, nếu tiền tố có độ dài $i$ $\Rightarrow$ còn $n-i$ ký tự còn lại chưa được sử dụng và sắp xếp tùy ý nên: 
$$
\texttt{DP}(P[1 \ldots i]) = (n-i)!
$$
- Ví dụ: $\texttt{DP}(\texttt{a??})=2!$ có $2$ hoán vị tương ứng là $\texttt{"abc"}$ và $\texttt{"acb"}$.

<!-- Ở bài toán mở đầu, ta có thể tính nhanh số lá trong một nút con bằng một hàm giai thừa. Trong những bài toán khác, $DP(prefix)$ thường được tính bằng một hàm quy hoạch động. -->

### Yêu cầu 1: Ranking

<!-- Cho xâu hoán vị $P$, xác định thứ hạng $\texttt{Rank}(P)$ trong thứ tự từ điển. -->
Cho xâu hoán vị $P$, xác định thứ hạng của $P$ trong thứ tự từ điển.
<!-- xác định thứ hạng $\text{Rank}(P)$ theo thứ tự từ điển. -->
Để tính được thứ hạng của xâu hoán vị đề bài, ta đếm số nút lá nằm bên trái nó trong cây, rồi cộng thêm $1$.

Trên cây đệ quy, xét đường đi từ gốc đến nút lá tương ứng với $P$. Tại mỗi vị trí $i$, tiền tố $P[1 \ldots i-1]$ đã được cố định. Ta xét các lựa chọn ký tự cho vị trí $i$:

- Với mỗi ký tự $\texttt{ch}$ chưa được sử dụng và $\texttt{ch}<P[i]$, nếu lựa chọn $\texttt{ch}$ tại vị trí $i$, ta sẽ tạo thành một nhánh có tiền tố $(P[1\ldots i-1]+ \texttt{ch})$.
- Do $\texttt{ch} < P[i]$ nên các hoán vị thuộc nhánh này đều được liệt kê trước $P$.

Nhờ vậy, ta không cần duyệt qua từng nút lá thuộc nhánh này mà chỉ cần cộng số lá $\texttt{DP}(P[1 \ldots i-1]+\texttt{ch})$.

<!-- Do đó ta không cần duyệt vào nhánh tương ứng với tiền tố này mà chỉ cần cộng số lá $DP(P[1 \dots i-1]+\texttt{ch})$ vào $rank$. -->

<!-- $$    
\mathrm{rank}(P)
=1+\sum_{i=1}^{n}
\sum_{\substack{ch<P[i]\\ch\notin\{P_1,P_2,\dots ,P_{i-1}\}}}
DP(P[1 \dots i-1]+\texttt{ch})
$$ -->

**Ví dụ:** Với $n=3$, ta cần xác định thứ hạng của hoán vị $\texttt{"cba"}$:
<!-- ![Untitled Diagram-Copy of Page-3.drawio](https://hackmd.io/_uploads/HkP4waKJQx.svg) -->

<div align="center">
  <img src="https://hackmd.io/_uploads/B17g_LWemg.svg" width="100%">
</div>
<!-- ![Untitled Diagram-Copy of Page-3.drawio (1)](https://hackmd.io/_uploads/B17g_LWemg.svg) -->

<!-- ![lexi-Copy of Page-3.drawio](https://hackmd.io/_uploads/HJzinAb6fx.svg) -->
<!-- ![lexi-Copy of Page-3.drawio (3)](https://hackmd.io/_uploads/HJ8dvm5Tze.svg) -->


- Vị trí $i=1$: Các ký tự chưa được dùng nhỏ hơn $\texttt{`c'}$ là $\texttt{`a'}$ và $\texttt{`b'}$, tương ứng với hai nhánh $\texttt{a??}$ và $\texttt{b??}$. Hai nhánh này nằm hoàn toàn bên trái $\texttt{"cba"}$:
$$
\texttt{cnt} = \texttt{DP}(\texttt{a??}) + \texttt{DP}(\texttt{b??}) = 2! + 2! = 4
$$
* Vị trí $i=2$: Ký tự chưa dùng nhỏ hơn $\texttt{`b'}$ là $\texttt{`a'}$, tương ứng với nhánh $\texttt{ca?}$. 
$$
\texttt{cnt} = \texttt{cnt} + \texttt{DP}(\texttt{ca?}) = 4 + 1 = 5
$$
* Vị trí $i=3$: chỉ còn ký tự $\texttt{`a'}$.

Có $5$ nút lá nằm bên trái $\texttt{"cba"}$, như vậy thứ hạng của $\texttt{"cba"}=5 + 1 = 6$.
<!-- $$
\Rightarrow \texttt{Rank}(\texttt{"cba"}) = 5 + 1 = 6
$$ -->


**Cài đặt:**
```cpp=
void prepare() { // Chuẩn bị trước hàm giai thừa
    fact[0] = 1;
    for (int i = 1; i <= 20; ++i) fact[i] = fact[i - 1] * i;
    return;
}

long long Rank(int n, char P[]) {
    bool used[26] = {};
    long long cnt = 0;

    for (int i = 1; i <= n; ++i) {
        for (char ch = 'a'; ch < P[i]; ++ch)
            if (!used[ch - 'a'])
                // ch chưa được sử dụng và ch < P[i]:
                // nhánh có tiền tố (P[1..i-1]+ch) nằm hoàn toàn bên trái P
                cnt += fact[n - i];

        used[P[i] - 'a'] = true; // Đánh dấu ký tự P[i] đã được sử dụng
    }
    return cnt + 1;
}
```
> Độ phức tạp $\mathcal{O}(n^{2})$.

<!-- **Ghi chú:** Về bản chất, với dạng bài toán đếm số xâu thỏa một điều kiện nào đó mà nhỏ hơn xâu của đề bài, bài toán Ranking có ý tưởng tương tự với Quy hoạch động chữ số, các bạn có thể đọc thêm ở [bài viết](https://wiki.vnoi.info/algo/dp/digit-dp). -->

### Yêu cầu 2: Un-ranking 

Cho số nguyên $k$, tìm xâu hoán vị thứ $k$ theo thứ tự từ điển.

<!-- Gọi xâu hoán vị thứ $k$ ta cần tìm là $cur$. -->

Nhận xét rằng, các hoán vị có chung một tiền tố luôn nằm liên tiếp nhau trong thứ tự từ điển. Khi thử thêm một ký tự theo thứ tự tăng dần, ta có thể xác định khoảng thứ hạng của từng nhánh con tương ứng.

Từ đây, ta có thể bỏ qua những nhánh con có khoảng thứ hạng nằm bên trái $k$ và chỉ đi vào những nhánh chứa $k$.


Giả sử $n=4, k=15$, ta cần tìm hoán vị thứ $15$ có độ dài $4$.
- Vị trí $i=1$: 
  - Nhánh $\texttt{a???}$: thứ hạng từ $1$ đến $6$, không chứa $15$.
  - Nhánh $\texttt{b???}$: thứ hạng từ $7$ đến $12$, không chứa $15$.
  - Nhánh $\texttt{c???}$: thứ hạng từ $13$ đến $18$, chứa $15$ $\Rightarrow$ Hoán vị cần tìm có tiền tố $\texttt{"c???"}$.
- Vị trí $i=2$: các ký tự chưa dùng là $\texttt{`a'}$, $\texttt{`b'}$, $\texttt{`d'}$:
  - Nhánh $\texttt{ca??}$: thứ hạng từ $13$ đến $14$, không chứa $15$.
  - Nhánh $\texttt{cb??}$: thứ hạng từ $15$ đến $16$, chứa $15$ $\Rightarrow$ Hoán vị cần tìm có tiền tố $\texttt{"cb??"}$.
- Vị trí $i=3$, các ký tự chưa dùng là $\texttt{`a'}$, $\texttt{`d'}$:
  - Nhánh $\texttt{cba?}$: thứ hạng từ $15$ đến $15$, chứa $15$ $\Rightarrow$ Hoán vị cần tìm có tiền tố $\texttt{"cba?"}$.
- Vị trí $i=4$: chỉ còn ký tự $\texttt{`d'}$ $\Rightarrow$ Hoán vị cần tìm là $\texttt{"cbad"}$.
<!-- ![Untitled Diagram-Copy of Copy of Page-3.drawio (1)](https://hackmd.io/_uploads/ByntuTtJXx.svg) -->
<!-- ![Untitled Diagram-Copy of Copy of Page-3.drawio (2)](https://hackmd.io/_uploads/H1y3_pFyml.svg) -->

<!-- <div align="center">
  <img src="https://hackmd.io/_uploads/HkdaCIRyQg.svg" width="100%">
</div> -->

<div align="center">
  <img src="https://hackmd.io/_uploads/rkZH4x6eXg.svg" width="100%">
</div>
<!-- ![Untitled Diagram-Copy of Copy of Page-3.drawio (5)](https://hackmd.io/_uploads/rkZH4x6eXg.svg) -->

<!-- ![Untitled Diagram-Copy of Copy of Page-3.drawio (3)](https://hackmd.io/_uploads/HkdaCIRyQg.svg) -->
<!-- ![Untitled Diagram-Copy of Copy of Page-3.drawio (4)](https://hackmd.io/_uploads/SyKTQeaxml.svg) -->

**Cài đặt:**

Gọi xâu hoán vị thứ $k$ ta cần tìm là $\texttt{cur}$.

Ta xây dựng lần lượt các ký tự từ trái sang phải. Ở mỗi vị trí $i$, phần tiền tố từ $1$ đến $i-1$ đã được cố định, ta lần lượt thử thêm ký tự $\texttt{ch}$ theo thứ tự tăng dần. 

-   Nếu $\texttt{DP}(\texttt{cur}[1\ldots i-1]+\texttt{ch})<k$, các hoán vị trong nhánh này nằm hoàn toàn bên trái $k$, ta bỏ qua nhánh này và cập nhật $k = k-\texttt{DP}(\texttt{cur}[1\ldots i-1]+\texttt{ch})$.
-   Ngược lại, nếu $\texttt{DP}(\texttt{cur}[1\ldots i-1]+\texttt{ch}) \ge k$, xâu hoán vị thứ $k$ cần tìm nằm trong nhánh này, ta cố định $\texttt{cur}[i]=\texttt{ch}$.

```cpp=
void unRank(long long k, char cur[]) {
    for (int i = 1; i <= n; ++i) {
        for (char ch = 'a'; ch <= 'a' + n - 1; ++ch) {
            if (used[ch - 'a']) continue; // Nếu ký tự ch đã được điền trước đó thì bỏ qua

            if (fact[n - i] < k) {
                // Nhánh tương ứng cur[i] = ch nằm hoàn toàn bên trái k
                k -= fact[n - i];
            } else {
                // Hoán vị cần tìm thuộc nhánh này
                used[ch - 'a'] = 1;
                cur[i] = ch;
                break;
            }
        }
    }
}
```
> Độ phức tạp $\mathcal{O}(n^{2})$.

## Áp dụng


### Bài toán 1: [VNOJ - Số hiệu tổ hợp](https://oj.vnoi.info/problem/shth)

#### Đề bài

Cho tập hợp $A$ gồm $N$ phần tử. Mỗi tập con gồm $K$ ($1 \le K \le N$) phần tử của $A$ được gọi là một tổ hợp chập $K$ của $N$ phần tử đã cho. Các tổ hợp được đánh số từ $1$ đến $\displaystyle\binom{N}{K}$.

Yêu cầu bài toán:
1. Cho số hiệu $S$ của một tổ hợp chập $K$ của $N$ số nguyên dương đầu tiên, hãy tìm tổ hợp chập đó.
2. Cho tổ hợp chập $K$ của $N$ số nguyên dương đầu tiên, hãy tính số hiệu của tổ hợp chập đó.

Ví dụ: Với $N=4, K=2$, ta có $C_4^{2}=6$ tổ hợp chập $2$ của $4$ phần tử. Các tổ hợp được sắp xếp theo thứ tự từ điển:

$$
\{(1,2), (1,3), (1,4), (2,3), (2,4), (3,4)\}
$$

#### Giới hạn

- $N \le 300$
- $1 \le K \le N$, $S \le \displaystyle\binom{N}{K}$.
<!-- **Giới hạn:** $N \le 300$, $1 \le K \le N$, $S \le C_{n}^{k}=6$. -->

<!-- **Example:**
 
```
Input:
3 2
2
2 3
 
Output:
1 3 
3
```
 -->

#### Lời giải

Gọi $B$ $=$ $(B_1$, $B_2$, $\ldots$, $B_K)$ là một tổ hợp chập $K$ của $N$, với $1$ $\le$ $B_1$ $<$ $B_2$ $<$ $\cdots$ $<$ $B_K$ $\le$ $N$.

Xét tiền tố $(B_1,B_2,\ldots,B_i)$, đã có $i$ phần tử được điền và phần tử cuối cùng được điền là $B_i$.

$$
\overbrace{B_1,\ B_2,\ \ldots,\ B_i}^{\text{prefix}}
\quad
\overbrace{B_{i+1},\ \ldots,\ B_K}^{K-i\text{ phần tử còn lại}}
$$

Để hoàn thành tổ hợp, ta cần tiếp tục điền thêm $K-i$ phần tử còn lại thỏa $B_i$$<$$B_{i+1}$$<\cdots<B_K$$\le N$.

Phần hậu tố $K-i$ phần tử còn lại <!-- $B_{i+1}, B_{i+2}\dots,B_K$ --> được chọn từ tập các số nguyên lớn hơn $B_i$. Do đó, số trạng thái tổ hợp tương ứng với tiền tố $B[1 \ldots i]$ là tổ hợp số cách chọn $K-i$ phần tử còn lại từ tập $N-B_i$ số:

$$
\texttt{DP}(B[1 \ldots i])=\binom{N-B_i}{K-i}=C_{N-B_i}^{K-i}
$$

**Ví dụ:** với $N=6, K=4$, tiền tố đã được điền là $(1, 3, ?, ?)$, ta có $\texttt{DP}(1, 3, ?, ?)=C_{6-3}^{4-2}=C_{3}^{2}=3$ tương ứng với $3$ tổ hợp là $(1, 3, 4, 5)$, $(1, 3, 4, 6)$, $(1, 3, 5, 6)$.

:::spoiler **Cài đặt ranking & un-ranking**
<!-- **Cài đặt** -->
```cpp=
#include <bits/stdc++.h>
using namespace std;

const int maxN = 305;

int N, B[maxN], S, K;

struct Combinator {
    int nck[maxN][maxN];

    void prepare(int n) {
        for (int i = 0; i <= n; ++i) {
            nck[i][0] = nck[i][i] = 1;
            for (int j = 1; j < i; ++j)
                nck[i][j] = nck[i - 1][j - 1] + nck[i - 1][j];
        }
        return;
    }

    int Ckn(int k, int n) {
        if (k > n || k < 0) return 0;
        return nck[n][k];
    }
} Comb;

void unRank(int k) { // unranking: Cho thứ hạng k -> tìm tổ hợp thứ k
    int last = 0;

    for (int i = 1; i <= K; ++i) {
        for (int j = last + 1; j <= N; ++j)
            // Thử chọn lần lượt các số j cho vị trí thứ i
            if (Comb.Ckn(K - i, N - j) < k)
                k -= Comb.Ckn(K - i, N - j);
            else {
                cout << j << " ";
                last = j;
                break;
            }
    }
    cout << '\n';
    return;
}

int Rank(int B[]) { // ranking: Cho trạng thái tổ hợp B -> tìm thứ hạng của B
    int cnt = 0, last = 0;

    for (int i = 1; i <= K; ++i) {
        for (int j = last + 1; j < B[i]; ++j)
            // Xét lần lượt các số j cho phần tử thứ i
            // Do j < B[i] => nhánh (B[1], B[2],..., B[i-1], j) nằm hoàn toàn bên trái của B
            cnt += Comb.Ckn(K - i, N - j);

        last = B[i];
    }
    return cnt + 1;
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);

    cin >> N >> K;
    cin >> S;
    for (int i = 1; i <= K; ++i) cin >> B[i];

    // Chuẩn bị trước công thức tổ hợp chập
    Comb.prepare(N);

    unRank(S);
    cout << Rank(B);

    return 0;
}
```
:::

> Độ phức tạp $\mathcal{O}(N^{2})$.

Giới hạn $N \le 300, K \le N$, số lượng trạng thái tổ hợp có thể vượt quá giới hạn của số nguyên 64-bit. Để AC được bài này ta cần phải cài đặt xử lí số lớn (Bignum). 
<!-- Các bạn có thể tham khảo cách cài đặt ở [bài viết](https://oj.vnoi.info/post/232-obitidev). -->

### Bài toán 2: [VNOJ - Dãy số Catalan](https://oj.vnoi.info/problem/catalan)

#### Đề bài

Cho số nguyên dương $n$. Dãy Catalan cấp $n$ là dãy $C[1], C[2], \ldots, C[2n+1]$ gồm các số nguyên không âm thỏa mãn:

- $C[1] = C[2n+1] = 0$
- Với mọi $1 \le i \le 2n$ thì $C[i]$ và $C[i+1]$ hơn kém nhau đúng $1$ đơn vị.

Các dãy Catalan cấp $n$ được sắp xếp theo thứ tự từ điển và đánh số từ $1$.

Yêu cầu bài toán:

1. Cho một dãy Catalan cấp $n$, tìm thứ hạng của dãy đó.
2. Cho số nguyên dương $k$, tìm dãy Catalan cấp $n$ có thứ hạng $k$.

#### Giới hạn

- $n \le 15$.

<!-- **Example:**

```
Input:
4
0 1 2 3 2 1 2 1 0
12

Output:
12
0 1 2 3 2 1 2 1 0
``` -->

#### Lời giải

Xét tiền tố của dãy Catalan $C[1], C[2], C[3], \ldots, C[i]$, đã điền được $i$ phần tử và phần tử cuối cùng được điền là $C[i]$.

Để hoàn thành dãy, ta cần tiếp tục điền phần hậu tố $C[i+1], C[i+2], \ldots, C[2n+1]$.

Xét các lựa chọn cho phần tử $C[i+1]$:
- $C[i+1]=C[i]-1$ (nếu $C[i] \ne 0$).
- hoặc $C[i+1]=C[i]+1$.

Khi duyệt tăng dần theo thứ tự từ điển, nhánh tương ứng với $C[i+1]=C[i]-1$ sẽ nằm bên trái nhánh tương ứng với $C[i+1]=C[i]+1$.

Nhận thấy số cách điền phần hậu tố chỉ phụ thuộc vào vị trí $i$ và giá trị $C[i]$, không phụ thuộc vào các phần tử đứng trước, miễn là tiền tố đã hợp lệ. 


Do đó, ta định nghĩa $\texttt{DP}(C[1 \ldots i])=\texttt{DP}(i, j)$ là số dãy Catalan có chung phần tiền tố $C[1 \ldots i]$. Nói cách khác $\texttt{DP}(i, j)$ là số cách điền phần hậu tố $C[i+1]$$,C[i+2]$$,\ldots$$, C[2n+1]$, tương ứng với $j=C[i]$.

**Xây dựng công thức QHĐ:**

- Trường hợp cơ sở: phần tử thứ $2n+1$ của dãy Catalan cố định bằng $0$.
$$
\texttt{DP}(2n+1, 0)=1
$$
<!-- - Nếu trạng thái của ta đang là $DP(i, j)$ với $j=C[i]$, ta chọn phần tử $C[i+1]$: -->
- Nếu trạng thái của ta đang là $\texttt{DP}(i, j)$, ta có công thức chuyển trạng thái:
	- Trường hợp $1$, chọn $C[i+1]=j-1$ (nếu $j \ne 0$): $\texttt{DP}(i, j) \mathrel{+=} \texttt{DP}(i+1, j-1)$.
	- Trường hợp $2$, chọn $C[i+1]=j+1$: $\texttt{DP}(i, j) \mathrel{+=} \texttt{DP}(i+1, j+1)$.

**Xây dựng hàm QHĐ:**
```cpp=
// Khởi tạo mảng dp[i][j]
memset(dp, -1, sizeof(dp));
```

```cpp=
// Hàm quy hoạch động DP(i, j)
long long DP(int i, int j) {
    if (i == 2 * n + 1) { // Trường hợp cơ sở
        return (j == 0);
    }
    if (dp[i][j] != -1) return dp[i][j];

    long long res = 0;

    // Lựa chọn C[i + 1] = j - 1
    if (j != 0) res += DP(i + 1, j - 1);

    // Lựa chọn C[i + 1] = j + 1
    res += DP(i + 1, j + 1);

    return dp[i][j] = res;
}
```

<!-- Các bạn có thể tham khảo cách cài đặt khử đệ qui ở [đây](https://oj.vnoi.info/problem/catalan/editorial). -->
Để khử đệ quy, ta có thể chuyển sang kiểu duyệt Bottom-Up.

```cpp=
// Trường hợp cơ sở
dp[2 * n + 1][0] = 1;

for (int i = 2 * n; i >= 1; --i) {
    for (int j = 0; j <= 2 * n; ++j) {
        if (j != 0) dp[i][j] += dp[i + 1][j - 1];
        dp[i][j] += dp[i + 1][j + 1];
    }
}
```

:::spoiler **Cài đặt ranking & un-ranking**
<!-- **Cài đặt** -->
```cpp=
#include <bits/stdc++.h>
using namespace std;

const int maxN = 35 + 5;

int n, C[maxN], k;
long long dp[maxN][maxN];

void prepare() {
    // Trường hợp cơ sở
    dp[2 * n + 1][0] = 1;

    for (int i = 2 * n; i >= 1; --i) {
        for (int j = 0; j <= 2 * n; ++j) {
            if (j != 0) dp[i][j] += dp[i + 1][j - 1];
            dp[i][j] += dp[i + 1][j + 1];
        }
    }
    return;
}

long long Rank(int C[]) { // Cho dãy Catalan C -> Tìm thứ hạng của dãy C
    long long cnt = 0;

    // C[1] = 0 là cố định

    for (int i = 2; i <= 2 * n + 1; ++i) {
        if (C[i - 1] - 1 >= 0) {
            // Nếu C[] thuộc nhánh trái C[i] = C[i - 1] - 1:
            if (C[i] == C[i - 1] - 1)
                continue;
            else
                // Nếu C[] không thuộc nhánh trái C[i] = C[i - 1] - 1:
                cnt += dp[i][C[i - 1] - 1];
        }

        // Còn lại, C[i] thuộc nhánh phải C[i] = C[i - 1] + 1:
    }
    return cnt + 1;
}

int cur[maxN];

void unRank(long long k) { // Cho số nguyên k -> Tìm dãy Catalan thứ k
    cur[1] = 0;

    for (int i = 2; i <= 2 * n + 1; ++i) {
        // Thử nhánh trái cur[i] = cur[i - 1] - 1
        if (cur[i - 1] - 1 >= 0) {
            if (dp[i][cur[i - 1] - 1] < k) 
                k -= dp[i][cur[i - 1] - 1];
            else {
                cur[i] = cur[i - 1] - 1;
                continue;
            }
        }

        // Thử nhánh phải cur[i] = cur[i - 1] + 1
        cur[i] = cur[i - 1] + 1;
    }

    for (int i = 1; i <= 2 * n + 1; ++i) cout << cur[i] << " ";
    return;
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);

    cin >> n;
    for (int i = 1; i <= 2 * n + 1; ++i) cin >> C[i];
    cin >> k;

    prepare();

    cout << Rank(C) << '\n';
    unRank(k);

    return 0;
}
```
:::
> - Độ phức tạp: $\mathcal{O}(n^2)$ là chi phí để tiền xử lí tính trước bảng $\texttt{dp}$. 
> - Còn chi phí cho ranking & un-ranking chỉ mất $\mathcal{O}(n)$.

### Bài toán 3: [VNOJ - Dãy ngoặc](https://oj.vnoi.info/problem/bracket)

#### Đề bài

Dãy ngoặc và cấp của nó được định nghĩa đệ quy như sau:
* Xâu rỗng là dãy ngoặc cấp $0$.
* Nếu $A$ là dãy ngoặc cấp $k$ thì $\texttt{(} A \texttt{)}$ là dãy ngoặc cấp $k+1$.
* Nếu $A, B$ là các dãy ngoặc thì $AB$ cấp bằng số lớn hơn trong cấp của $A$ và $B$.

Cho hai số nguyên dương $N$ và $k$. Gọi $S$ là tập tất cả các dãy ngoặc cấp $k$ có độ dài $N$. Hãy:
1. Cho biết $S$ có bao nhiêu phần tử.
2. Cho trước một dãy ngoặc thuộc $S$, hãy cho biết thứ tự từ điển của dãy đó trong tập $S$.

**Ví dụ:** với $N=6, K=2$ thì tập $S$ gồm $3$ dãy ngoặc đúng cấp $2$: $S = \{ \texttt{(()())},\ \texttt{(())()},\ \texttt{()(())} \}$.


#### Giới hạn:
- $N \le 60$
- $K \le \displaystyle\frac{N}{2}$

#### Lời giải

Nhắc lại một chút về dãy ngoặc đúng:

- Dãy ngoặc đúng khi và chỉ khi số dấu ngoặc mở bằng số dấu ngoặc đóng, và trong mọi tiền tố của dãy, số dấu ngoặc mở không nhỏ hơn số dấu ngoặc đóng. 
- Cấp của dãy ngoặc theo định nghĩa của đề bài là độ sâu lồng nhau lớn nhất.

Giả sử ta đã điền được phần tiền tố $s[1 \ldots i]$ của dãy ngoặc đúng cấp $k$. Khi điền $s[i+1]$, hai đại lượng ta cần quan tâm là:
- $\texttt{cur}$: (số lượng ngoặc mở $-$ số lượng ngoặc đóng) trong tiền tố từ $1 \ldots i$, tức là số ngoặc đang mở hiện có trong Stack (điều kiện $\texttt{cur} \ge 0$).
- $\texttt{deg}$: là cấp của tiền tố dãy ngoặc hiện tại, tức giá trị lớn nhất của $\texttt{cur}$ từng đạt được khi điền $s[1 \ldots i]$ (điều kiện khi $i=N$ thì cấp của dãy ngoặc $\texttt{deg}=k$).
 
Hai đại lượng $\texttt{cur}$ và $\texttt{deg}$ ta có thể tính song song trong lúc duyệt dãy ngoặc. Khi duyệt tăng dần theo thứ tự từ điển, nhánh tương ứng với lựa chọn $s[i+1] = \texttt{'('}$ sẽ được liệt kê trước nhánh tương ứng $s[i+1] = \texttt{')'}$.

<!-- **Ví dụ:** tiền tố `(((())????` có $\mathrm{cur} = 2$ và $\mathrm{deg} = 4$. -->


**Xây dựng công thức quy hoạch động:**

$$
\texttt{DP}(s[1 \ldots i]) = \texttt{DP}(i, \texttt{deg}, \texttt{cur})
$$

<!-- - Nếu $i=N$ thì trả về $1$ nếu $(deg=k$ và $cur=0)$, tương ứng với đã điền đủ $N$ ký tự cho dãy ngoặc, và dãy ngoặc có cấp là $k$. -->
- Trường hợp cơ sở: nếu $i=N$ thì trả về $1$ nếu $(\texttt{deg}=k$ và $\texttt{cur}=0)$, tương ứng trạng thái dãy ngoặc đúng đã điền đủ $N$ ký tự và có cấp là $K$.
- Chuyển trạng thái:
	- Trường hợp $1$, mở thêm một ngoặc mở, $s[i+1] = \texttt{`('}$: $\texttt{DP}(i, \texttt{deg}, \texttt{cur}) \mathrel{+=} \texttt{DP}(i+1, \max(\texttt{cur}+1, \texttt{deg}), \texttt{cur}+1)$.
  - Trường hợp $2$, nếu $\texttt{cur} > 0$ tức trong Stack đang còn ngoặc mở $\texttt{`('}$, ta có thể thêm một ngoặc đóng, $s[i+1] = \texttt{`)'}$: $\texttt{DP}(i, \texttt{deg}, \texttt{cur}) \mathrel{+=} \texttt{DP}(i+1, \texttt{deg}, \texttt{cur}-1)$



**Xây dựng hàm QHĐ:**
```cpp=
// Khởi tạo mảng dp[i][deg][cur]
memset(dp, -1, sizeof(dp));
```

```cpp=
// Hàm DP(i, deg, cur)
long long DP(int i, int deg, int cur) {
    if (i == n) {
        return (cur == 0 && deg == k);
    }
    if (dp[i][deg][cur] != -1) return dp[i][deg][cur];

    long long res = 0;

    // TH1
    res += DP(i + 1, max(deg, cur + 1), cur + 1);

    // TH2
    if (cur - 1 >= 0) res += DP(i + 1, deg, cur - 1);

    return dp[i][deg][cur] = res;
}
```
<!-- ::: -->

:::spoiler **Cài đặt**
<!-- **Cài đặt** -->
```cpp=
#include <bits/stdc++.h>
using namespace std;

const int maxN = 60 + 5;

int n, k;
long long dp[maxN][maxN][maxN];
string s;

long long DP(int i, int deg, int cur) {
    if (i == n) {
        return (cur == 0 && deg == k);
    }
    if (dp[i][deg][cur] != -1) return dp[i][deg][cur];

    long long res = 0;

    // TH1
    res += DP(i + 1, max(deg, cur + 1), cur + 1);

    // TH2
    if (cur - 1 >= 0) res += DP(i + 1, deg, cur - 1);

    return dp[i][deg][cur] = res;
}

long long Rank(string s) { // Cho dãy ngoặc s, tính thứ hạng của s
    int cur = 0, deg = 0;
    long long cnt = 0;

    for (int i = 1; i <= n; ++i) {
        // Nhánh s[i] == '(' nằm bên trái nhánh s[i] == ')':
        if (s[i] == ')') cnt += DP(i, max(cur + 1, deg), cur + 1);

        // Cập nhật deg, cur
        if (s[i] == '(') ++cur;
        else --cur;
        deg = max(deg, cur);
    }
    return cnt + 1;
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);

    cin >> n >> k;
    cin >> s;
    s = " " + s;

    // Khởi tạo mảng DP[i][deg][cur]
    memset(dp, -1, sizeof(dp));

    // Yêu cầu 1: Tính số lượng dãy ngoặc đúng cấp k, tương ứng với tiền tố rỗng:
    cout << DP(0, 0, 0) << '\n';

    // Yêu cầu 2: Tính thứ hạng của dãy ngoặc đúng s
    cout << Rank(s);

    return 0;
}
```
:::
> Độ phức tạp thuật toán: $\mathcal{O}(N^{3})$. 
<!-- > - Còn độ phức tạp của ranking chỉ \mathcal{O}(N).  -->

Bài tập cho các bạn độc giả: bổ sung yêu cầu với phần ***un-ranking***, cho số nguyên $M$, tìm dãy ngoặc đúng cấp $k$ đứng thứ $M$ trong thứ tự từ điển.

### Bài toán 4: [IOI 2008 - Linear Garden](https://oj.uz/problem/view/IOI08_linear_garden)

#### Đề bài

Cho xâu $S$ gồm $N$ ký tự $\texttt{L}$ và $\texttt{P}$. Xâu được gọi là cân bằng nếu mọi đoạn con liên tiếp có số lượng ký tự $\texttt{L}$ và $\texttt{P}$ chênh nhau không quá $2$. Các xâu cân bằng độ dài $N$ được xếp theo thứ tự từ điển ($\texttt{L}$ trước $\texttt{P}$), đánh số từ $1$.

Yêu cầu bài toán: Cho $N$, số nguyên $M$ và một xâu cân bằng $S$ có độ dài $N$. Hãy tính số hiệu của $S$ trong thứ tự từ điển của tất cả các xâu cân bằng độ dài $N$, lấy modulo $M$.

#### Giới hạn

- $1 \le N \le 10^{6}$
- $7 \le M \le 10^{7}$.
- Giới hạn bộ nhớ: $64$ MB.

#### Ví dụ

```
Input:
5
7
PLPPL

Output:
5
```
Giải thích:
Số hiệu của $\texttt{PLPPL}$ là $12$, nên kết quả là $12 \bmod 7 = 5$.

#### Lời giải

Gọi $L[i], P[i]$ lần lượt là tổng tiền tố số ký tự $\texttt{L}$ và $\texttt{P}$ trong đoạn $S[1 \ldots i]$.

Khi đó, với một đoạn con bất kỳ $[j \ldots i]$, độ chênh lệch giữa số lượng $\texttt{L}$ và $\texttt{P}$ là:
<!-- 
$|$ số lượng `L` trong đoạn  $[j..i]$ $-$ số lượng `P` trong đoạn  $[j..i]|$ -->

$$
|(L[i] - L[j-1]) - (P[i] - P[j-1])|
$$
$$
=|(L[i]-P[i])-(L[j-1]-P[j-1])|
$$

Để một xâu $S$ thõa mãn điều kiện với mọi đoạn con liên tiếp, số lượng ký tự $\texttt{L}$ và $\texttt{P}$ không chênh lệch quá $2$ thì:
$$
|(L[i]-P[i])-(L[j-1]-P[j-1])| \le 2, \quad  1 \le j \le i \le N
$$
$$
\Leftrightarrow \max_{0 \le i \le N} (L[i] - P[i]) - \min_{0 \le i \le N} (L[i] - P[i]) \le 2
$$

Giả sử ta đã chọn được tiền tố $S[1 \ldots i]$, những đại lượng ta cần quan tâm tiếp tục chọn ký tự $S[i+1]$ là:
- $\texttt{cur} = L[i] - P[i]$.
- $\texttt{mi}=\min(L[j] - P[j])$ với $0 \le j \le i$.
- $\texttt{ma}=\max(L[j] - P[j])$ với $0 \le j \le i$.


với điều kiện $\texttt{ma}-\texttt{mi} \le 2$.


Ta có thể xây dựng quy hoạch động đệ quy có nhớ như sau:

$$
\texttt{DP}(S[1 \ldots i]) = \texttt{DP}(i, \texttt{cur}, \texttt{mi}, \texttt{ma})
$$

Khi chọn $S[i+1]$, ta có công thức chuyển trạng thái:

- Trường hợp $1$, thêm $\texttt{L}$: $\texttt{cur'} = \texttt{cur} + 1$, $\texttt{ma'} = \max(\texttt{ma}, \texttt{cur}+1)$.

$$
\texttt{DP}(i, \texttt{cur}, \texttt{mi}, \texttt{ma}) \mathrel{+=} \texttt{DP}(i+1, \texttt{cur}+1, \texttt{mi}, \max(\texttt{ma}, \texttt{cur}+1))
$$

- Trường hợp $2$, thêm $\texttt{P}$: $\texttt{cur'} = \texttt{cur} - 1$, $\texttt{mi'} = \min(\texttt{mi}, \texttt{cur}-1)$.

$$
\texttt{DP}(i, \texttt{cur}, \texttt{mi}, \texttt{ma}) \mathrel{+=} \texttt{DP}(i+1, \texttt{cur}-1, \min(\texttt{mi}, \texttt{cur}-1), \texttt{ma})
$$

<!-- :::spoiler **Cài đặt** -->
**Xây dựng hàm QHĐ:**

```cpp=
// Chuẩn bị mảng QHĐ dp:
memset(dp, -1, sizeof(dp));
```

```cpp=
// Lưu ý:
// -2 <= cur <= 2
// -2 <= mi <= 0
// 0 <= ma <= 2
// Với trạng thái QHĐ DP(i, cur, mi, ma) ta phải cộng offset = 2 cho cur và mi (dp[i][offset + cur][offset + mi][ma]) để tránh truy cập phần tử âm.
const int offset = 2;

template<typename T> void ADD(T &res, const T &val) { res += val; res %= M; }

int DP(int i, int cur, int mi, int ma) {
    if (i == N) return 1;
    if (dp[i][offset + cur][offset + mi][ma] != -1) return dp[i][offset + cur][offset + mi][ma];

    int res = 0;

    // TH1
    if (max(ma, cur + 1) - mi <= 2) ADD(res, DP(i + 1, cur + 1, mi, max(ma, cur + 1)));

    // TH2
    if (ma - min(mi, cur - 1) <= 2) ADD(res, DP(i + 1, cur - 1, min(mi, cur - 1), ma));

    return dp[i][offset + cur][offset + mi][ma] = res;
}
```
> - Độ phức tạp thời gian: $\mathcal{O}(N \times 5 \times 3 \times 3)$.
> - Độ phức tạp bộ nhớ: $\mathcal{O}(N \times 5 \times 3 \times 3)$. 
> - Với $N = 10^{6}$, mảng $\texttt{dp}[N][5][3][3]$ gồm $45 \times 10^{6}$ số kiểu `int`, chiếm $4 \times 45 \times 10^{6}$ $= 180 \times 10^{6} (\texttt{bytes})$ $\approx 180$ MB vượt quá giới hạn bộ nhớ $64$ MB của đề bài..

**Tối ưu bộ nhớ:**

Với bài toán ***Ranking*** trong *quy hoạch động thứ tự từ điển*, khi xây dựng hàm quy hoạch động, giá trị của trạng thái quy hoạch động $\texttt{DP}(i, \dots)$ tại vị trí $i$ chỉ phụ thuộc vào các trạng thái $\texttt{DP}(i+1, \dots)$ tại vị trí $i+1$. 

Do đó, thay vì lưu tất cả các dòng ứng với mỗi vị trí $i$ của bảng $\texttt{dp}$, ta chỉ cần duy trì và sử dụng luân phiên $2$ dòng $i$ và $i+1$ bảng quy hoạch động. Đồng thời duyệt xâu $S$ theo chiều ngược lại (từ phải sang trái) để tính thứ hạng.

Từ đây, bảng quy hoạch động $\texttt{dp}[N][5][3][3]$ được rút gọn thành bảng $\texttt{dp}$ với $2$ dòng: $\texttt{dp}[2][5][3][3]$.
:::spoiler **Cài đặt**
<!-- **Cài đặt** -->
```cpp=
#include <bits/stdc++.h>
using namespace std;

const int maxN = 1e6 + 5;
const int offset = 2;

int N, M, dp[2][5][3][3], pre_cur[maxN], pre_mi[maxN], pre_ma[maxN];
string S;

template<typename T> void ADD(T &res, const T &val) { res += val; res %= M; }

int Rank(string S) {
    int cur = 0, mi = 0, ma = 0;
    int cnt = 0;

    for (int i = 1; i <= N; ++i) {
        if (S[i] == 'L') ++cur; else --cur;
        mi = min(mi, cur); ma = max(ma, cur);

        pre_cur[i] = cur;
        pre_mi[i] = mi; pre_ma[i] = ma;
    }

    for (int i = N; i >= 1; --i) {
        for (int cur = -2; cur <= 2; ++cur)
            for (int mi = -2; mi <= 0; ++mi)
                for (int ma = 0; ma <= 2; ++ma) {
                    if (i == N) {
                        dp[i & 1][offset + cur][offset + mi][ma] = 1;
                        continue;
                    }

                    int res = 0;
                    // TH1
                    if (max(ma, cur + 1) - mi <= 2)
                        ADD(res, dp[(i + 1) & 1][offset + cur + 1][offset + mi][max(ma, cur + 1)]);

                    // TH2
                    if (ma - min(mi, cur - 1) <= 2)
                        ADD(res, dp[(i + 1) & 1][offset + cur - 1][offset + min(mi, cur - 1)][ma]);
                    dp[i & 1][offset + cur][offset + mi][ma] = res;
                }

        if (S[i] == 'P') { 
            cur = pre_cur[i - 1];
            mi = pre_mi[i - 1]; ma = pre_ma[i - 1];

            if (max(ma, cur + 1) - mi <= 2)
                ADD(cnt, dp[i & 1][offset + cur + 1][offset + mi][max(ma, cur + 1)]);
        }
    }

    return (cnt + 1) % M;
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);

    cin >> N >> M >> S;
    S = " " + S;

    cout << Rank(S);

    return 0;
}
```
:::

Ngoài ra, bạn đọc có thể tham khảo cách xây dựng công thức đếm trực tiếp tại [IOI 2008 Tasks and Solutions](https://ioinformatics.org/files/ioi2008solutions.pdf).

<!-- ## Tài liệu tham khảo -->

<!-- - [https://arxiv.org/pdf/2210.17021](https://arxiv.org/pdf/2210.17021)
- [https://mathweb.ucsd.edu/~ebender/CombText/ch-3.pdf](https://mathweb.ucsd.edu/~ebender/CombText/ch-3.pdf)
- [https://c.sambuz.com/941399/5fb1f7da49d69.pdf](https://c.sambuz.com/941399/5fb1f7da49d69.pdf)
- [https://catalogimages.wiley.com/images/db/pdf/9780470044926.excerpt.pdf](https://catalogimages.wiley.com/images/db/pdf/9780470044926.excerpt.pdf)
- atcoder.jp/contests/tdpc/tasks/tdpc_lexicographical -->

 
## Bài tập mở rộng

- [Find a Word](https://cses.fi/177/task/F)
- [CSES - Permutation Order](https://cses.fi/problemset/task/3397)
- [ICPC 2023 miền Bắc - H: Inversions](https://oj.vnoi.info/problem/hn07)
- [Thứ tự dãy con](https://oj.vnoi.info/problem/c11seq2)
- [VOI 17 Bài 5 - Xâu đối xứng](https://oj.vnoi.info/problem/voi17_qpalin)
- [VOI 19 Bài 3 - Số siêu đối xứng](https://oj.vnoi.info/problem/voi19_aspal)
- [AtCoder ABC 215 C - One More aab aba baa](https://atcoder.jp/contests/abc215/tasks/abc215_c)
- [CSES - Substring Order I](https://cses.fi/problemset/task/2108)
- [CSES - Substring Order II](https://cses.fi/problemset/task/2109)
- [Thứ tự dãy ngoặc](https://oj.vnoi.info/problem/adbrack)
- [QOJ 4824 - Bracket-and-bar Sequences](https://qoj.ac/problem/4824)
- [Tag DP Thứ tự từ điển VNOJ](https://oj.vnoi.info/problems/?type=6&point_start=&point_end=)

<!-- * [CSES - Permutation Order](https://cses.fi/problemset/task/3397)
* [VOI 17 Bài 5 - Xâu đối xứng](https://oj.vnoi.info/problem/voi17_qpalin)
* [VOI 19 Bài 3 - Số siêu đối xứng](https://oj.vnoi.info/problem/voi19_aspal)
* C - [One More aab aba baa](https://atcoder.jp/contests/abc215/tasks/abc215_c)
* [CSES - Substring Order II](https://cses.fi/problemset/task/2109)
* [Dãy ngoặc](https://oj.vnoi.info/problem/bracket)
* [Thứ tự dãy ngoặc](https://oj.vnoi.info/problem/adbrack)
* [Tag DP Thứ tự từ điển VNOJ](https://oj.vnoi.info/problems/?type=6&point_start=&point_end=) -->
