---
title: Thành phần song liên thông đỉnh và Block-Cut Tree
description: 
published: true
date: 2026-12-16T14:40:50.841Z
tags: 
editor: markdown
dateCreated: 2026-12-16T13:30:32.315Z
---

# Thành phần song liên thông đỉnh và Block-Cut Tree

Tác giả:
- Hồ Văn Thế - Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM.

Reviewer:
- Nguyễn Viết Tưởng - Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM.
- Nguyễn Tấn Minh - Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM.

<!-- > **Mục lục**

- [Giới thiệu](#Giới-thiệu)
- [Kiến thức cần biết](#Kiến-thức-cần-biết)
- [Định nghĩa](#Định-nghĩa)
- [Bài toán mở đầu](#Bài-toán-mở-đầu)
- [Ý tưởng](#Ý-tưởng)
  - [Tiền xử lí](#Tiền-xử-lí)
  - [Xây dựng Block-Cut Tree](#Xây-dựng-Block-Cut-Tree)
  - [Tính chất](#Tính-chất)
- [Ví dụ](#Ví-dụ)
- [Mở rộng](#Mở-rộng)
- [Phụ lục](#Phụ-lục)
  - [Tài liệu tham khảo](#Tài-liệu-tham-khảo)
  - [Bài tập ứng dụng](#Bài-tập-ứng-dụng)

--- -->
[toc]

## Giới thiệu

**Block-Cut Tree** (hay còn gọi là **block-cutpoint tree**) là một cấu trúc cây dùng để biểu diễn một **đồ thị vô hướng** thông qua các **thành phần song liên thông đỉnh** và **đỉnh khớp** của nó.

Để thuận tiện theo dõi bài viết này, bạn đọc cần biết các thuật toán duyệt đồ thị cơ bản (DFS, BFS,...) và các khái niệm về [khớp, cầu](https://wiki.vnoi.info/algo/graph-theory/Depth-First-Search-Tree.md).

<!-- > Giúp xử lí các truy vấn liên quan đến khả năng kết nối giữa các đỉnh. -->

## Định nghĩa

**Khớp** (*cut vertex / articulation point*): là một đỉnh mà khi xóa nó cùng các cạnh kề, số thành phần liên thông của đồ thị tăng lên.

**Thành phần song liên thông đỉnh** (hay *biconnected component*): là một đồ thị con liên thông cực đại không có đỉnh khớp của riêng nó. Trong bài viết này, ta mặc định "thành phần song liên thông" là thành phần song liên thông đỉnh và gọi tắt là TPSLT. Một loại thành phần liên thông khác có tên tương tự là *thành phần song liên thông cạnh* (hay *2-edge connected component*) sẽ được nhắc ở cuối bài viết. 

<!-- **Biconnected component** (BCC / thành phần song liên thông đỉnh): là một đồ thị con liên thông cực đại không có đỉnh khớp của riêng nó. -->

TPSLT có một vài tính chất sau:

- Trong một TPSLT có ít nhất $3$ đỉnh, giữa hai đỉnh bất kì luôn tồn tại ít nhất $2$ đường đi đơn mà không trùng lặp đỉnh trung gian
- Cạnh cầu nối $2$ đỉnh cũng được tính là một BCC vì nó không có đỉnh khớp
- Mỗi cạnh của đồ thị gốc thuộc đúng một BCC duy nhất, hai BCC khác nhau có chung nhiều nhất là $1$ đỉnh và nó phải là đỉnh khớp.

Trong bài viết này các đỉnh sẽ được đánh số từ $1$.

## Thành phần song liên thông đỉnh

Trước khi đến với block-cut tree, ta sẽ tìm hiểu nhanh về cách liệt kê các thành phần song liên thông đỉnh trên một đồ thị.

### Bài toán: [Library Checker - Biconnected Components](https://judge.yosupo.jp/problem/biconnected_components)

Cho một **đồ thị vô hướng** gồm $N$ đỉnh, $M$ cạnh và không có khuyên. Phân rã đồ thị thành các TPSLT và in ra tập đỉnh của từng thành phần.

> [!NOTE]
> Để thuận tiện cho việc xây dựng block-cut tree sau này, chúng ta sẽ kết hợp luôn việc tìm các đỉnh khớp trong bài này.

### Ý tưởng

Ta có thể sử dụng thuật toán **Tarjan** để tìm các đỉnh khớp đồng thời kết hợp với `stack` chứa các đỉnh để xác định các TPSLT.

Xét $v$ là một con của $u$ trên cây DFS, nếu $\texttt{low}[v] \ge \texttt{num}[u]$ thì cây con gốc $v$ không thể đi tới một tổ tiên của $u$ mà không đi qua $u$.

Do đó, các đỉnh từ $v$ trở xuống đang nằm trên `stack` cùng với $u$ tạo thành một TPSLT hoàn chỉnh và có thể được tách ra.

### Tìm khớp và TPSLT

Chúng ta cần dùng **Tarjan** như bình thường để tìm khớp kết hợp với `comps` để lưu lại các TPSLT.

```cpp=
void dfs(int u = 1, int parentEdge = -1){
    num[u] = low[u] = ++timeDfs;
    st.push(u); //stack chứa danh sách các đỉnh theo thứ tự dfs
    for(auto [v, id] : a[u]){
        if(id == parentEdge) continue;

        if(num[v]) low[u] = min(low[u], num[v]);
        else{
            dfs(v, id);
            low[u] = min(low[u], low[v]);
            if(low[v] >= num[u]){
                if(num[u] > 1 || num[v] > 2) isCutNode[u] = 1; // kiểm tra có phải khớp không
                //đẩy thêm một TPSLT mới
                comps.push_back({u});
                while(comps.back().back() != v){
                    comps.back().push_back(st.top());
                    st.pop();
                }
            }
        }
    }
}
```

> [!NOTE]
> Có thể đồ thị không liên thông dẫn đến tìm sai khớp do đó mỗi lần dfs lại cần gán cho $\texttt{timeDfs} = 0$
>
> Đồng thời cần chú ý xử lí riêng **đỉnh cô lập** vì nó cũng được tính là một TPSLT

Sau đây là hoạt ảnh minh họa cho quá trình tìm đỉnh khớp và TPSLT bằng thuật toán Tarjan:

![bct_tarjan_1mb](https://hackmd.io/_uploads/SJ4BjM3ymx.gif)

## Block-cut Tree

### Bài toán: [CSES - Forbidden Cities](https://cses.fi/problemset/task/1705)

Cho một **đồ thị vô hướng liên thông** gồm $n$ đỉnh, $m$ cạnh và $q$ truy vấn. Mỗi truy vấn gồm ba đỉnh $a, b, c$, hãy kiểm tra xem có tồn tại đường đi từ $a$ đến $b$ mà **không đi qua đỉnh $c$** hay không.

- **Ràng buộc:** $n, q \le 10^5$, $m \le 2 \cdot 10^5$.
- **Thuật toán ngây thơ:** Mỗi truy vấn, DFS/BFS từ đỉnh $a$ sao cho không thăm đỉnh $c$, từ đó kiểm tra xem có tới được đỉnh $b$ hay không.
  - Độ phức tạp: $\mathcal{O}(q \cdot (n + m))$. <br>

### Ý tưởng

Để xây dựng Block-Cut Tree, ta sử dụng các **TPSLT** và **đỉnh khớp** đã tìm được ở phần trên



Sau khi xác định được các thành phần này:

- Mỗi TPSLT được tạo thành một **block node**.
- Mỗi đỉnh khớp được tạo thành một **cut node**.
- Nối một block node với một cut node nếu đỉnh khớp đó thuộc TPSLT tương ứng.

Kết quả thu được là một cây, trong đó các block node và cut node xen kẽ nhau.

### Xây dựng Block-Cut Tree

Với mỗi đỉnh khớp (**cut node**) sẽ được cấp cho một index mới đồng thời duyệt lại các TPSLT để tạo thành **block node** và thêm cạnh nối giữa **cut node** và **block node**.

```cpp=
// root[u] lưu node trên Block-Cut Tree đại diện cho đỉnh u
void build(){
    nodeId = 0;
    for(int i = 1 ; i <= n ; ++i){
        if(isCutNode[i]) root[i] = ++nodeId; // khởi tạo lại index cho từng khớp
    }

    while((int)comps.size()){
        ++nodeId;
        for(int u : comps.back()){
            if(!isCutNode[u]) root[u] = nodeId; //các đỉnh cùng nằm trong TPSLT sẽ được gộp lại thành 1 block node
            else{ // thêm cạnh giữa cut node và block node
                adj[root[u]].push_back(nodeId);
                adj[nodeId].push_back(root[u]);
            }
        }
        comps.pop_back();
    }
}
```

> **Độ phức tạp:** $\mathcal{O}(V + E)$.

> [!NOTE]
> Hai TPSLT khác nhau có thể cùng chứa một đỉnh khớp, nhưng một đỉnh không phải đỉnh khớp chỉ thuộc đúng một TPSLT.

:::spoiler Chứng minh Block-Cut Tree là cây

Để chứng minh Block-Cut Tree là cây, ta cần chứng minh Block-Cut Tree không tồn tại chu trình.

Giả sử Block-Cut Tree tồn tại một chu trình. Khi đó sẽ tồn tại hai **block node** khác nhau mà giữa chúng có ít nhất hai đường đi khác nhau qua các **cut node**.

Điều này đồng nghĩa với việc các TPSLT tương ứng không thực sự bị phân cách bởi một đỉnh khớp, do đó chúng có thể gộp lại thành một đồ thị con lớn hơn mà vẫn không xuất hiện đỉnh khớp.

Điều này mâu thuẫn với tính **cực đại** trong định nghĩa của TPSLT.

Suy ra Block-Cut Tree là một cây.

:::

Sau đây là hoạt ảnh minh họa quá trình nén đồ thị thành Block-cut Tree:

![bct_build_1mb](https://hackmd.io/_uploads/rJiaoGnJ7e.gif)

Sau khi nén đồ thị, Block-cut Tree có hình dạng như sau:

![bct_before_after.png](/algo/graph/bcc-blockcut/bct_before_after.png)

### Tính chất

- Là một cây được nối đan xen giữa các **block node** và **cut node** do đó là một đồ thị hai phía.
- Số lượng đỉnh của cây có thể lên đến $2 \cdot V$ với $V$ là số lượng đỉnh của đồ thị ban đầu.
- Bậc của một **cut node** chính là số TPSLT chứa đỉnh khớp đó.
- Với hai đỉnh $u, v$ trong đồ thị ban đầu, các **cut node** nằm trên đường đi giữa $\texttt{root}[u]$ và $\texttt{root}[v]$ chính là các đỉnh khớp mà mọi đường đi từ $u$ đến $v$ trong đồ thị ban đầu đều phải đi qua.

## Ví dụ

### [Educational Codeforces Round 42 — F. Simple Cycles Edges](https://codeforces.com/contest/962/problem/F)

#### Đề bài

Cho một đồ thị vô hướng gồm $n$ đỉnh và $m$ cạnh. Đồ thị không nhất thiết liên thông, không có khuyên và không có hai cạnh trùng nhau.

Một **chu trình đơn** là một chu trình mà mỗi đỉnh xuất hiện đúng một lần.

Hãy tìm tất cả các cạnh thuộc **đúng một chu trình đơn** trong đồ thị.

#### Lời giải

Bài này rất thích hợp để luyện tập tìm TPSLT. Do đó nhiệm vụ cần làm là tách đồ thị thành các TPSLT và kiểm tra xem số lượng cạnh của TPSLT có bằng số lượng đỉnh hay không, nếu có thì đó là **chu trình đơn** và tất cả các cạnh thuộc chu trình đều thỏa yêu cầu đề.

> [!NOTE]
> Để dễ xử lí các truy vấn liên quan đến cạnh, thay vì dùng `stack` chứa các đỉnh thì mình sẽ dùng `stack` chứa các cạnh.

:::spoiler Code tham khảo
```cpp=
#include <bits/stdc++.h>

using namespace std;

const int maxN = 1e5 + 5;

int n, m;

vector<pair<int, int>> a[maxN];
stack<int> st;
int nodeId;
int num[maxN], low[maxN], timeDfs;
vector<vector<int>> comps;
int compSize[2 * maxN];
pair<int, int> edges[maxN];
int ans[maxN];
bool vis[maxN];

void dfs(int u, int parentEdge){
    num[u] = low[u] = ++timeDfs;
    for(auto [v, id] : a[u]){
        if(id == parentEdge) continue;

        if(num[v]){
            if(num[v] < num[u]){
                st.push(id);
                low[u] = min(low[u], num[v]);
            }
        }
        else{
            st.push(id);
            dfs(v, id);
            low[u] = min(low[u], low[v]);
            if(low[v] >= num[u]){
                comps.emplace_back();
                while(st.top() != id){
                    comps.back().push_back(st.top());
                    st.pop();
                }
                comps.back().push_back(st.top());
                st.pop();
            }
        }
    }
}

void build(){
    while((int)comps.size()){
        ++nodeId;
        compSize[nodeId] = (int)comps.back().size();
        int diff = 0;
        for(int id : comps.back()){
            int u = edges[id].first;
            int v = edges[id].second;

            diff += (vis[u] == 0);
            vis[u] = 1;
            diff += (vis[v] == 0);
            vis[v] = 1;
        }
        for(int id : comps.back()){
            int u = edges[id].first;
            int v = edges[id].second;

            if(diff == compSize[nodeId]) ans[id] = 1;
            vis[u] = vis[v] = 0;
        }

        comps.pop_back();
    }
}
vector<int> res;

int main(){
    ios_base::sync_with_stdio(0);
    cin.tie(0);

    cin >> n >> m;
    for(int i = 1 ; i <= m ; ++i){
        int u, v; cin >> u >> v;
        a[u].push_back({v, i});
        a[v].push_back({u, i});
        edges[i] = {u, v};
    }
    for(int i = 1 ; i <= n ; ++i){
        if(!num[i]) dfs(i, -1);
    }
    build();

    for(int i = 1 ; i <= m ; ++i){
        if(ans[i]) res.push_back(i);
    }

    cout << (int)res.size() << '\n';
    for(int u : res) cout << u << " ";
    return 0;
}
```
:::

### [CSES — Forbidden Cities](https://cses.fi/problemset/task/1705)

Quay lại với bài toán ở mục Block-Cut Tree, chúng ta cần xác định các đỉnh đại diện cho 3 đỉnh $a, b, c$ trên Block-Cut Tree từ đó bài toán quay trở về thành kiểm tra xem đường đi từ $a$ tới $b$ trên cây có đi qua $c$ hay không. <br>

> [!NOTE]
> Nếu $c$ không phải là đỉnh khớp ($c$ khác $a$ và $b$) thì luôn có cách đi từ $a$ tới $b$ mà không đi qua $c$.

:::spoiler Code tham khảo
```cpp=
#include <bits/stdc++.h>
using namespace std;

const int maxN = 1e5 + 5;
const int LOG = 18;

int n, m, q;

vector<pair<int, int>> a[maxN];
vector<int> adj[2 * maxN];

stack<int> st;
vector<vector<int>> comps;

int nodeId, root[maxN];
bool isCutNode[maxN];
int num[maxN], low[maxN], timeDfs;

void dfs(int u, int parentEdge){
    num[u] = low[u] = ++timeDfs;
    st.push(u);

    for(auto [v, id] : a[u]){
        if(id == parentEdge) continue;

        if(num[v]) low[u] = min(low[u], num[v]);
        else{
            dfs(v, id);
            low[u] = min(low[u], low[v]);

            if(low[v] >= num[u]){
                if(num[u] > 1 || num[v] > 2) isCutNode[u] = 1;
                comps.push_back({u});
                while(comps.back().back() != v){
                    comps.back().push_back(st.top());
                    st.pop();
                }
            }
        }
    }
}

void build(){
    for(int i = 1 ; i <= n ; ++i){
        if(isCutNode[i]){
            root[i] = ++nodeId;
        }
    }

    while((int)comps.size()){
        ++nodeId;
        for(int u : comps.back()){
            if(!isCutNode[u]){
                root[u] = nodeId;
            }
            else{
                adj[root[u]].push_back(nodeId);
                adj[nodeId].push_back(root[u]);
            }
        }
        comps.pop_back();
    }
}

int up[LOG][2 * maxN];
int depth[2 * maxN];

void dfsLca(int u){
    for(int v : adj[u]){
        if(v == up[0][u]) continue;

        depth[v] = depth[u] + 1;
        up[0][v] = u;

        for(int k = 1 ; k < LOG ; ++k)
            up[k][v] = up[k - 1][up[k - 1][v]];

        dfsLca(v);
    }
}

int jump(int u, int dist){
    if(dist < 0) return -1;
    for(int k = 0 ; k < LOG ; ++k){
        if((dist >> k) & 1){
            u = up[k][u];
        }
    }

    return u;
}

int getLca(int u, int v){
    if(depth[u] < depth[v]) swap(u, v);

    u = jump(u, depth[u] - depth[v]);

    if(u == v) return u;

    for(int k = LOG - 1 ; k >= 0 ; --k){
        if(up[k][u] != up[k][v]){
            u = up[k][u];
            v = up[k][v];
        }
    }

    return up[0][u];
}

int main(){
    ios_base::sync_with_stdio(0);
    cin.tie(0);

    cin >> n >> m >> q;

    for(int i = 1 ; i <= m ; ++i){
        int u, v;
        cin >> u >> v;

        a[u].push_back({v, i});
        a[v].push_back({u, i});
    }

    dfs(1, -1);
    build();
    dfsLca(1);

    while(q--){
        int u, v, c;
        cin >> u >> v >> c;

        if(u == c || v == c){
            cout << "NO\n";
            continue;
        }

        if(!isCutNode[c]){
            cout << "YES\n";
            continue;
        }

        u = root[u];
        v = root[v];
        c = root[c];

        bool flag = false;
        int lca = getLca(u, v);

        if(depth[c] >= depth[lca]){
            int ver = jump(u, depth[u] - depth[c]);
            if(ver == c) flag = true;
            ver = jump(v, depth[v] - depth[c]);
            if(ver == c) flag = true;
        }

        cout << (flag ? "NO\n" : "YES\n");
    }
    return 0;
}
```
:::

### [APIO 2018 — Duathlon](https://qoj.ac/problem/192)

#### Đề bài

Cho một đồ thị vô hướng gồm $n$ đỉnh và $m$ cạnh.

Cần chọn ba đỉnh phân biệt $s, c, f$ sao cho tồn tại một **đường đi đơn** bắt đầu từ $s$, đi qua $c$ và kết thúc tại $f$.

Hãy đếm số bộ ba có thứ tự $(s, c, f)$ thỏa mãn điều kiện trên.

#### Lời giải

Ở bài này để dễ làm hơn, chúng ta cần một quan sát khác: thay vì mỗi **block node** chỉ nối với các **cut node**, ta giữ nguyên tất cả $n$ đỉnh gốc và nối mỗi **block node** với **mọi đỉnh** thuộc TPSLT tương ứng. Khi đó cây thu được luôn xen kẽ giữa **đỉnh gốc** và **block node**.

Với mỗi cặp đỉnh gốc $(s, f)$ cố định, tập các đỉnh có thể đi qua trên mọi đường đi đơn từ $s$ đến $f$ chính là hợp tất cả các đỉnh nằm trong các **block node** trên đường đi từ $s$ đến $f$ trên cây. Ta gán trọng số:
- Mỗi **block node** có trọng số bằng số đỉnh thuộc BCC tương ứng (gọi tắt là $|B|$)
- Mỗi **đỉnh gốc** (kể cả đỉnh khớp lẫn đỉnh thường) có trọng số bằng $-1$.

Khi đó, **tổng trọng số các nút trên đường đi từ $s$ đến $f$ trên cây** bằng số cách chọn $c$ hợp lệ trong các trường hợp sau:
- **Nếu $s, f$ thuộc cùng một BCC ($B_1$):** đường đi trên cây là $s \to B_1 \to f$, tổng trọng số là $(-1) + |B_1| + (-1) = |B_1| - 2$ (loại đúng hai trường hợp $c = s$ và $c = f$).
- **Nếu $s, f$ thuộc hai BCC khác nhau (kể cả khi $s$ hoặc $f$ là đỉnh khớp):** đường đi trên cây có dạng $s \to B_1 \to x_1 \to B_2 \to \dots \to B_k \to f$. Cộng kích thước các $|B_i|$ sẽ tính dư 2 đầu mút $s, f$ và tính lặp mỗi đỉnh khớp trung gian $x_i$ đúng 2 lần (do $x_i$ thuộc cả $B_i$ và $B_{i+1}$). Nhờ trọng số $-1$ ở mọi đỉnh gốc, ta trừ đúng 1 lần tại $s$ và $f$ (kể cả khi $s$ hay $f$ là khớp vì sẽ loại đi trường hợp $c = s$ hoặc $c = f$), và 1 lần trùng tại mỗi khớp trung gian $x_i$, do đó bằng đúng $|B_1 \cup \dots \cup B_k| - 2$.

Khi đó, thay vì duyệt từng cặp $(s, f)$, ta dùng **DP on tree** tính đóng góp của từng nút $u$ trên cây: lấy trọng số $\texttt{weight}[u]$ nhân với số cặp có thứ tự $(s, f)$ (là các đỉnh gốc) có đường đi đi qua $u$.

> [!TIP]
> Với bài **CSES — Forbidden Cities** (và các bài truy vấn giữa 2 đỉnh nói chung), ta cũng có thể tạo cây theo cách nối trực tiếp mọi đỉnh trong BCC với **block node** tương ứng. Khi đó bài toán sẽ xử lí gọn hơn.

:::spoiler Code tham khảo
```cpp=
#include <bits/stdc++.h>

using namespace std;

const int maxN = 1e5 + 5;

int n, m;

vector<pair<int, int>> a[maxN];

stack<int> st;
int nodeId;
int num[maxN], low[maxN], timeDfs;

int numVer;
vector<int> adj[2 * maxN];
vector<vector<int>> comps;

void dfs(int u, int parentEdge){
    num[u] = low[u] = ++timeDfs;
    st.push(u);
    ++numVer;
    for(auto [v, id] : a[u]){
        if(id == parentEdge) continue;

        if(num[v]){
            low[u] = min(low[u], num[v]);
        }
        else{
            dfs(v, id);
            low[u] = min(low[u], low[v]);
            if(low[v] >= num[u]){
                comps.push_back({u});
                while(comps.back().back() != v){
                    comps.back().push_back(st.top());
                    st.pop();
                }
            }
        }
    }
}

int subSize[2 * maxN];
int weight[2 * maxN];

long long ans = 0;

void build(){
    while((int)comps.size()){
        ++nodeId;
        weight[nodeId] = (int)comps.back().size();
        for(int u : comps.back()){
            adj[u].push_back(nodeId);
            adj[nodeId].push_back(u);
        }
        comps.pop_back();
    }
}

void calcAnswer(int u, int parentNode){
    subSize[u] = (u <= n);
    for(int v : adj[u]) if(v != parentNode){
        calcAnswer(v, u);
        ans += 2ll * subSize[u] * weight[u] * subSize[v];
        subSize[u] += subSize[v];
    }
    ans += 2ll * weight[u] * subSize[u] * (numVer - subSize[u]);
}

int main(){
    ios_base::sync_with_stdio(0);
    cin.tie(0);

    cin >> n >> m;
    for(int i = 1 ; i <= m ; ++i){
        int u, v; cin >> u >> v;
        a[u].push_back({v, i});
        a[v].push_back({u, i});
    }
    for(int i = 1 ; i <= n ; ++i) weight[i] = -1;
    nodeId = n;
    for(int i = 1 ; i <= n ; ++i){
        if(!num[i]){
            numVer = 0;
            dfs(i, -1);
            build();
            calcAnswer(i, -1);
        }
    }

    cout << ans;
    return 0;
}
```
:::

### [QOJ 9041 — Equal Measure](https://qoj.ac/contest/1913/problem/9041)

#### Đề bài

Cho $T$ test, mỗi test gồm một đơn đồ thị vô hướng liên thông có $n$ đỉnh và $m$ cạnh ($\sum n, \sum m \le 5 \cdot 10^5$).

Kiểm tra xem tất cả các **chu trình đơn** (độ dài $\ge 3$) trong đồ thị có **cùng một độ dài** hay không. Nếu đồ thị không có chu trình đơn nào thì vẫn xem là thỏa mãn.

#### Lời giải

Ở bài này, đồ thị thỏa mãn khi và chỉ khi mọi BCC có từ $3$ đỉnh trở lên đều chỉ chứa các chu trình đơn cùng độ dài, đồng thời tất cả các BCC này cũng có cùng một độ dài chu trình.

Xét một BCC có ít nhất $3$ đỉnh. Để mọi chu trình đơn trong BCC này có cùng độ dài, BCC đó chỉ có thể rơi vào đúng $2$ trường hợp sau:
- **Trường hợp $1$ — Chu trình đơn:** Mọi đỉnh trong BCC đều có bậc bằng $2$. Khi đó BCC có duy nhất một chu trình độ dài bằng số đỉnh của BCC.
- **Trường hợp $2$:** BCC có đúng $2$ đỉnh có bậc lớn hơn $2$ (gọi là $s$ và $t$), toàn bộ các đỉnh còn lại đều có bậc bằng $2$. Khi đó BCC gồm $k = \deg(s) = \deg(t)$ đường đi nối từ $s$ tới $t$.
  - Mọi chu trình đơn trong BCC được tạo bằng cách ghép $2$ đường đi bất kì trong $k$ đường này.
  - Do đó mọi chu trình có cùng độ dài khi và chỉ khi cả $k$ đường đi từ $s$ đến $t$ **đi qua đúng $d$ đỉnh** (khi đó mọi chu trình đều có độ dài $2 \cdot (d - 1)$).
  - Ta **BFS** xuất phát từ $s$ để kiểm tra mọi đường đi tới $t$ đều có cùng số lượng đỉnh $d$, đồng thời kiểm tra tổng số đỉnh của BCC khớp đúng với $(d - 2) \cdot k + 2$.

Cũng với **trường hợp $2$** đó, nếu như có thêm những đỉnh có bậc lớn hơn $2$, chúng lại vô tình tạo ra thêm các chu trình có độ dài lớn hoặc nhỏ hơn so với độ dài mong muốn là $2 \cdot (d - 1)$

Cuối cùng, ta chỉ cần kiểm tra độ dài chu trình của mọi BCC ($\ge 3$ đỉnh) có bằng nhau hay không.

- **Độ phức tạp:** $\mathcal{O}(n + m)$ cho mỗi bộ test.

> [!NOTE]
> Chúng ta cần tách các BCC **theo cạnh** thay vì đỉnh để có được trực tiếp tập cạnh nội bộ của từng BCC, giúp tính bậc và dựng đồ thị con để chạy BFS. Nếu chỉ tách theo đỉnh rồi duyệt lại danh sách kề gốc tại các đỉnh khớp (có thể thuộc rất nhiều BCC), thuật toán sẽ dễ bị TLE.

:::spoiler Code tham khảo
```cpp=
#include <bits/stdc++.h>
using namespace std;

const int maxN = 5e5 + 5;

int n, m;
vector<int> a[maxN];

stack<pair<int, int>> st;
int num[maxN], low[maxN], timeDfs;
vector<vector<pair<int, int>>> comps;

int deg[maxN], f[maxN];

void dfs(int u, int parentNode){
    num[u] = low[u] = ++timeDfs;
    for(int v : a[u]){
        if(v == parentNode) continue;

        if(num[v]){
            if(num[u] > num[v]){
                low[u] = min(low[u], num[v]);
                st.push({u, v});
            }
        }
        else{
            st.push({u, v});
            dfs(v, u);
            low[u] = min(low[u], low[v]);
            if(low[v] >= num[u]){
                comps.emplace_back();
                do{
                    comps.back().push_back(st.top());
                    st.pop();
                }while(comps.back().back() != make_pair(u, v));
            }
        }
    }
}

int main(){
    ios_base::sync_with_stdio(0);
    cin.tie(0);

    int T;
    cin >> T;
    while(T--){
        cin >> n >> m;
        timeDfs = 0;
        for(int i = 1 ; i <= n ; ++i){
            a[i].clear();
            num[i] = low[i] = deg[i] = 0;
        }
        while((int)st.size()) st.pop();
        comps.clear();

        for(int i = 1 ; i <= m ; ++i){
            int u, v;
            cin >> u >> v;
            a[u].push_back(v);
            a[v].push_back(u);
        }

        dfs(1, -1);

        for(int i = 1 ; i <= n ; ++i) a[i].clear();

        bool flag = true;
        int cur = -1;

        for(auto &com : comps){
            for(auto [u, v] : com) deg[u] = deg[v] = 0;

            vector<int> ver;
            for(auto [u, v] : com){
                if(!deg[u]) ver.push_back(u);
                if(!deg[v]) ver.push_back(v);
                ++deg[u];
                ++deg[v];
            }

            if((int)ver.size() <= 2) continue;

            int s = -1, t = -1;
            for(int u : ver){
                a[u].clear();
                f[u] = 0;
                if(deg[u] > 2){
                    if(s == -1) s = u;
                    else if(t == -1) t = u;
                    else{
                        flag = false;
                        break;
                    }
                }
            }

            if(s == -1){
                flag &= (cur == -1 || cur == (int)ver.size());
                cur = (int)ver.size();
                continue;
            }

            if(!flag) break;

            for(auto [u, v] : com){
                a[u].push_back(v);
                a[v].push_back(u);
            }

            queue<int> q;
            q.push(s);
            f[s] = 1;
            while((int)q.size()){
                int u = q.front();
                q.pop();
                if(u == t) continue;
                for(int v : a[u]){
                    if(f[v] == 0){
                        f[v] = f[u] + 1;
                        q.push(v);
                    }
                    if(v == t && f[u] + 1 != f[t]){
                        flag = false;
                        break;
                    }
                }
                if(!flag) break;
            }

            flag &= (1LL * (f[t] - 2) * deg[t] + 2 == (int)ver.size());

            int szCycle = f[t] * 2 - 2;
            flag &= (cur == -1 || cur == szCycle);
            cur = szCycle;

            if(!flag) break;
        }

        cout << (flag ? "Yes\n" : "No\n");
    }
    return 0;
}
```
:::

---

## Mở rộng

Nếu như **Block-Cut Tree** dựa trên TPSLT và đỉnh khớp thì **Bridge Tree** lại dựa trên 2-Edge-Connected Component (thành phần song liên thông cạnh) và cầu.

**Ví dụ cho Bridge Tree với đồ thị ban đầu:**
![bridge_tree.png](/algo/graph/bcc-blockcut/bridge_tree.png)

---

## Phụ lục

### Tài liệu tham khảo

- [USACO - BCCs and 2CCs](https://usaco.guide/adv/BCC-2CC)
- [Neel Mishra - Block-Cut Tree](https://neelmishra.github.io/blog/dsa/graphs/block-cut-tree)
- [Wolfram MathWorld - Block-Cut Tree](https://mathworld.wolfram.com/Block-CutTree.html)
- [Wikipedia - Biconnected component](https://en.wikipedia.org/wiki/Biconnected_component)

### Bài tập ứng dụng

- [POI — Blockade](https://szkopul.edu.pl/problemset/problem/eDt8w290owtatmCjad0O0ywk/site/?key=statement)
- [Valentines Day Contest 2020 — A. Leakage](https://codeforces.com/gym/102512/problem/A)
- [Niebanalne podróże](https://szkopul.edu.pl/problemset/problem/YY6-3ua-C1rt7q-97laWc0UP/site/?key=statement)
- [CodeChef June Challenge 2016 — SADPAIRS. Chef and Sad Pairs](https://www.codechef.com/problems/SADPAIRS)
- [TLE '17 Contest 1 — P6. Investment](https://dmoj.ca/problem/tle17c1p6)
- [CEOI 2015 Day 1 — Pipes](https://qoj.ac/problem/261)
