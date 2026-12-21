---
title: 数据结构 上机考两天突击清单
date: 2026-12-18
updated: 2026-12-20
tags:
- 数据结构
- 上机考试
- 突击清单
---

# 数据结构 上机考两天突击清单

> [!info] 两天怎么用
> 以 [[数据结构#评分标准|实验考试]] 和 [[数据结构实验题|九次实验的 45 道题]] 为范围。目标是读完题能选方法、关掉笔记能写出程序、换掉一个条件还能改对。时间和练习卷是自测建议，无法据此推断考试时长或原题概率。
>
> **现在就做**　新建空白 `practice.cpp`，先计时 10 分钟做 [[数据结构实验题#8.2 二分查找|8.2 二分查找]]。输入 `5 2` 和 `1 2 2 2 4`，应输出 `2`。若写成找到就返回，直接看 [[#02 左边界二分]]。若顺利通过，把 key 改成 5，看能否输出 6。

## 两天安排

按每天 **360 分钟净学习时间** 排，块与块之间休息，休息另计。每块从表里的第一道题开始。先看本机题面，盖住解答独写。其余关联题只需口述改法，有余力再做。

| 第一天 | 分钟 | 做到什么再换题 |
| --- | --- | --- |
| 启动与二分 01–02 | 40 | 完成 8.2，再把大于等于改成严格大于 |
| 数组与链表 03–04 | 50 | 写 1.6，用 1.2 解释为什么不能按读入顺序走 |
| 栈和队列 05–06 | 50 | 写 2.0，手算 1.3 命中后谁离队 |
| 矩阵与串 07–08 | 40 | 跑 3.0 的相消样例，默写 3.4 的两个回退位置 |
| 树与堆 09–11 | 85 | 独写 4.0，再改为 4.3。用 5.2 验证小根堆 |
| A 卷 | 70 | 只开题面，做完记录首次编译和通过时间 |
| 收尾 | 25 | 把错题压缩成一个失败输入，重写最卡的函数 |

| 第二天 | 分钟 | 做到什么再换题 |
| --- | --- | --- |
| 闭卷回忆 | 25 | 不看笔记复写昨天两处错误，过不了就优先修 |
| 图遍历与并查集 12–13 | 65 | 独写 6.0，手推 6.5 哪些边成环 |
| 图的应用 14–16 | 85 | 写 7.4 和 7.3，用 7.2 检查循环顺序 |
| 哈希与排序 17–19 | 70 | 做 8.4 或 9.3，再写 9.5 的并列排名 |
| B 卷 | 70 | 三题从空文件开始，不复制昨天代码 |
| 补漏 | 45 | 重写一道未通过题，再过一遍 [[#考前最后十分钟]] |

**如果每天只有 3 小时**　第一天用 30 分钟写二分和双指针，35 分钟练后缀式，60 分钟练由遍历建树，55 分钟练 A 卷前两题并订正。第二天用 45 分钟练 BFS，45 分钟练拓扑，35 分钟练排序，55 分钟练 B 卷后两题并订正。其他模板只读适用条件和易错行。

**过关规则**　独写 8 分钟仍没有思路，只看本节第一段。再过 5 分钟写不出核心循环，打开模板，手算一轮后关掉重写。到时仍失败就加入错题表。勾选表示关掉答案后能编译，过原样例和一道自造边界例。

# 第一天　把循环、递归和队列写熟

## 01 起手程序和输出

按严蔚敏《数据结构》（C 语言版）的存储结构来练，保留实验题的输入输出和判题约定。用 C++ 编译，主体保留数组、结构体和指针。输出参数用引用，普通排序用 sort。正文和折叠区提供不同写法，题目指定存储结构或算法时以题面为准。01 和 09 可直接运行。其余函数放在 01 的 main 前，按题替换主函数。10 的判完全树要带上 09 的 BiTree，14、15 复用 12 正文的 Arc 邻接表。

**引用怎么用**　函数要改调用者的变量时，形参写 `int &k`，调用只传 `k`。只读结构体用 `const Student &a`，省去整条记录的复制。链表和树仍用指针表示结点关系。

**先写在草稿纸上**　顺序表、后序数组默认从 0 开始。KMP 的串和小根堆从 1 开始。栈顶指向下一个空位，队尾指向下一处可写位置。MAXN 是示例容量，按题面放大，单独为哨兵、字符串结束符和双向边留空间。大数组放在函数外或加 static。

```cpp
#include <iostream>
#include <iomanip>
#include <string>
#include <sstream>
#include <limits>
#include <cstdlib>    // abs、malloc、free
#include <vector>
#include <stack>
#include <queue>
#include <algorithm>
#include <cstring>
#include <functional>
#include <map>
using namespace std;

typedef long long LL;
#define MAXN 100005
#define INF 4000000000000000000LL

int main(void)
{
    static int a[MAXN];
    int i,n;
    if (!(cin >> n)) return 0;
    for (i=0;i<n;i++) cin >> a[i];
    for (i=0;i<n;i++) {
        if (i) cout << " ";
        cout << a[i];
    }
    cout << '\n';
    return 0;
}
```

- 读到 -1 停用 `while (cin >> x && x!=-1)`。含空格的整行用 `string s; getline(cin,s);`。若刚用 `cin >> n` 且正文从下一行开始，先用 `cin.ignore(numeric_limits<streamsize>::max(), '\n');` 跳过本行余下内容，保留正文的开头空格。
- 五位地址用 `cout << setfill('0') << setw(5) << addr;`，空地址单独输出 -1。`setw` 只管下一项。百分比用 `cout << fixed << setprecision(2) << 100.0*cnt/n << '%';`，这两个格式设置会保留。
- [[数据结构实验题#1.4 多项式求和|1.4 多项式求和]] 读 n+1 个降幂系数。初值 `double res=0`，每读一个就做 `res=res*x+a`。零次多项式也要读常数项。
- [ ] 给程序输入 `3 9 0 -2`，检查首尾没有多余空格，再把输出改成逆序。

**上机选容器**　01 已包含下表所需头文件。`using namespace std;` 让你直接写 `queue` 和 `cout`。题目要求手写栈、循环队列或链表时，按指定结构实现。

| 要做什么 | 声明 | 最常用的操作 | 练习 |
| --- | --- | --- | --- |
| 按下标访问，数量不定 | `vector<int> a;` | `a.push_back(x)` 追加，`a[i]` 取值 | 03 交集、12 邻接表 |
| 先取最后放的 | `stack<int> s;` | `s.push(x)`，`s.top()`，`s.pop()` | 05 后缀式、彩虹瓶 |
| 先取最早放的 | `queue<int> q;` | `q.push(x)`，`q.front()`，`q.pop()` | 06 缓存、09 层序、14 拓扑 |

栈和队列先判非空，再取值，最后 `pop()`。`pop()` 只删除元素。`vector<int> a(n);` 已有 n 项，直接读入 `a[i]`。若打算逐个追加，就从空表开始。

### 常用函数速查

**多组数据先想清楚，下一组还要按原下标写吗？** 要保留原长度就用 `fill`，要从空表重新追加就用 `clear`。

| 目的 | 写法 | 执行后 |
| --- | --- | --- |
| 整个 int 数组清零 | `memset(a,0,sizeof a);` | 每个字节都变为 0 |
| 距离数组前 n 项置为 −1 | `fill(dist,dist+n,-1);` | 改动下标 0 到 n−1 |
| 一基数组下标 1 到 n 置为 INF | `fill(d+1,d+n+1,INF);` | 保留 d[0]，d 用 LL 数组 |
| 保留 vector 长度，全部清零 | `fill(v.begin(),v.end(),0);` | 原下标仍可用 |
| 重新建立 n 项 | `v.assign(n,-1);` | 长度变为 n，每项都是 −1 |
| 清空 vector、string、map | `v.clear();`、`str.clear();`、`db.clear();` | 元素数变为 0 |
| 清空 stack、queue、priority_queue | `while (!q.empty()) q.pop();` | 这三种容器都没有 `clear()` |

**容易写错的三处**

- `memset` 在 `<cstring>` 中，第三个参数是字节数。`memset(a,1,sizeof a)` 对常见的 4 字节 int 会得到 16843009。要每项都是 1，写 `fill(a,a+n,1);`。有 `string`、`vector` 等成员的结构体不要用 `memset` 清零。
- 函数形参 `int a[]` 和 `malloc` 得到的 `int *a` 都是指针，`sizeof a` 只给出指针大小。已知元素数 n 时，用 `fill(a,a+n,0);`。填二维数组时可逐行写 `for (int i=0;i<r;i++) fill(a[i],a[i]+c,0);`。
- `vector<int> v;` 执行 `v.clear()` 后不能直接写 `v[0]`。先 `v.push_back(x)` 或 `v.resize(n)`。`resize` 保留原来仍在范围内的元素，`assign` 会重写全部元素。

**第 12 节怎么选**　同一张图从不同起点跑 BFS，只重置访问标记。换一张图才清空邻接表。

```cpp
void ResetGraph(vector<int> g[],bool seen[],int n,bool newGraph)
{
    fill(seen,seen+n,false);       // 每轮遍历前清标记
    if (newGraph) {
        for (int i=0;i<n;i++) g[i].clear();  // 新图读边前清旧边
    }
}
```

**容器取值和删除**　下表各行独立。`empty()` 为空时返回 true，`size()` 返回元素个数。取栈顶、队头、队尾或删除元素前先判非空。

| 容器 | 放入 | 查看 | 删除 |
| --- | --- | --- | --- |
| `vector<int> v;` | `v.push_back(x)` | `v[i]`、`v.front()`、`v.back()` | `v.pop_back()` 删末项 |
| `stack<int> s;` | `s.push(x)` | `s.top()` 栈顶 | `s.pop()` |
| `queue<int> q;` | `q.push(x)` | `q.front()` 队头、`q.back()` 队尾 | `q.pop()` 删队头 |
| `priority_queue<int> h;` | `h.push(x)` | `h.top()` 最大值 | `h.pop()` 删堆顶 |

- **11 小根堆**　写 `priority_queue<int, vector<int>, greater<int> > h;`，此时 `h.top()` 取最小值。`greater` 在 `<functional>` 中。
- **17 账号**　`map<LL,string> db;` 用 `db[id]=pw;` 存密码，`db.find(id)==db.end()` 表示未注册。只查是否存在也可用 `db.count(id)`，结果为 0 或 1。`db.erase(id)` 删除该账号。直接读 `db[id]` 会创建缺失的键。
- **字符串**　`str.size()` 取长度，`str.substr(i,k)` 从下标 i 起最多取 k 个字符，`str.find("abc")==string::npos` 表示没找到。第 05 节用 `istringstream input(t); LL x; input >> x;` 把 `"-3"` 转成整数。

**`<algorithm>` 常用函数**　范围写成左闭右开，`a+n` 和 `v.end()` 都指向末项之后，不能解引用。

| 需求 | 写法 |
| --- | --- |
| 升序、降序 | `sort(a,a+n);`、`sort(v.begin(),v.end(),greater<int>());` |
| 第一个 ≥ x 的下标 | `int l=lower_bound(a,a+n,x)-a;` |
| 第一个 > x 的下标 | `int r=upper_bound(a,a+n,x)-a;` |
| 反转、交换 | `reverse(v.begin(),v.end());`、`swap(a[i],a[j]);` |
| 两数取小、取大 | `min(x,y)`、`max(x,y)`，两个参数用相同类型 |

二分两行按升序数组写，`r-l` 就是 x 的出现次数。找不到符合边界条件的元素时返回下标 n，检查 `l<n` 后再读 `a[l]`。

## 02 左边界二分

[[数据结构实验题#8.2 二分查找|8.2 二分查找]] · [[数据结构#9.1 静态查找表]]。只要题面出现“第一个不小于”，相等时还要继续往左找。未判定区间是左闭右开，左侧都是小于目标的数，右侧都是大于等于目标的数。

```cpp
int firstGE(int a[],int n,int key)
{
    int l=0,r=n,m;
    while (l<r) {
        m=l+(r-l)/2;
        if (a[m]>=key) r=m;
        else l=m+1;
    }
    return l;
}
```

**手算**　数组 `1 2 2 2 4`，目标 2。中点依次为 2、1、0，区间依次收缩到 `[0,2)`、`[0,1)`、`[1,1)`。函数返回 1，原题输出 `firstGE(a,n,key)+1`。总共读 n 个数，查找只需 $O(\log n)$。

- [ ] 改成首个严格大于时把 `>=` 改成 `>`，上例一基答案 5。若求是否存在，先判断 `l<n` 再访问 `a[l]`。

> [!tip]- STL 选写 · 8.2 两个边界
> 数组已升序，01 已包含 algorithm。lower_bound 找首个 ≥ key，upper_bound 找首个 > key。两者之差就是出现次数。若都没找到，位置为 n。
>
> ```cpp
> int FirstGE_STL(int a[],int n,int key)
> {
>     return int(lower_bound(a,a+n,key)-a);
> }
> int CountKey(int a[],int n,int key)
> {
>     return int(upper_bound(a,a+n,key)-lower_bound(a,a+n,key));
> }
> ```

## 03 连续段与有序归并

[[数据结构实验题#1.5 最长连续递增子序列|1.5 最长连续递增子序列]] 要保持原顺序且不能跳过元素。每到一个位置就立刻结算当前段，末段最长也不会漏。[[数据结构实验题#1.6 两个有序链表序列的交集|1.6 两个有序链表序列的交集]] 要求两个有序序列的交集，小的一方再也配不上，先丢掉。

```cpp
int LongestRun(int a[],int n,int &start)
{
    int i,left=0,best=0;
    start=0;
    for (i=0;i<n;i++) {
        if (i && a[i]<=a[i-1]) left=i;
        if (i-left+1>best) {
            best=i-left+1;
            start=left;
        }
    }
    return best;
}

typedef struct LNode {
    int data;
    struct LNode *next;
} LNode,*LinkList;

/* A、B 带头结点。复用 A 中的匹配结点，消耗两表。 */
LinkList Intersect(LinkList A,LinkList B)
{
    LinkList p=A->next,q=B->next,tail=A,t;
    while (p && q) {
        if (p->data<q->data) {
            t=p; p=p->next; free(t);
        } else if (p->data>q->data) {
            t=q; q=q->next; free(t);
        } else {
            tail->next=p; tail=p; p=p->next;
            t=q; q=q->next; free(t);
        }
    }
    tail->next=NULL;
    if (!p) p=q;
    while (p) { t=p; p=p->next; free(t); }
    B->next=NULL;
    return A;
}
```

**调用**　`int start,len=LongestRun(a,n,start);`，从 start 连打 len 项。1.6 的 A、B 各有独立头结点，头结点和数据结点都用 `LinkList p=(LinkList)malloc(sizeof(LNode));` 分配，分配成功后令 `p->next=NULL;`。调用 `Intersect(A,B);` 后从 A->next 输出，B 变空。输出完后用 `free` 逐个释放 A 的剩余结点和两个头结点。相等时两边各走一步，重复次数取较小值。详见 [[数据结构#2.3 线性表的链式表示和实现]]。

- [ ] `1 2 0 1` 要取第一段。`1 1 2` 与 `1 1 1` 的交集有两个 1。空结果按原题输出 `NULL`。若要并集，较小值也要收下，最后接余段。

> [!tip]- STL 选写 · 1.6 用 vector 求交集
> 允许顺序存储时调用 `PrintIntersection();`。两行分别读到 -1。相等时各走一步，保留重复次数。
>
> ```cpp
> void PrintIntersection()
> {
>     vector<int> a,b;
>     int x,i=0,j=0;
>     while (cin >> x && x!=-1) a.push_back(x);
>     while (cin >> x && x!=-1) b.push_back(x);
>     bool first=true;
>     while (i<(int)a.size() && j<(int)b.size()) {
>         if (a[i]<b[j]) i++;
>         else if (a[i]>b[j]) j++;
>         else {
>             if (!first) cout << ' ';
>             cout << a[i];
>             first=false;
>             i++; j++;
>         }
>     }
>     if (first) cout << "NULL";
>     cout << '\n';
> }
> ```

## 04 静态链表与循环编号

[[数据结构实验题#1.2 链表去重|1.2 链表去重]] · [[数据结构#静态链表]]。地址不是输入行号。先建立地址到数据的映射，再从头地址沿 next 走。先存保留链和删除链的地址，输出时用同组下一项重建后继。

```cpp
typedef struct { int key,next; } Node;
Node a[100000];
int keep[MAXN],drop[MAXN];

void PrintList(int b[],int n)
{
    int i;
    for (i=0;i<n;i++) {
        cout << setfill('0') << setw(5) << b[i] << ' ' << a[b[i]].key << ' ';
        if (i+1<n) cout << setw(5) << b[i+1];
        else cout << -1;
        cout << '\n';
    }
}
void SplitList(int h)
{
    int used[10001]={0},i=0,j=0,p,k;
    for (p=h;p!=-1;p=a[p].next) {
        k=abs(a[p].key);
        if (used[k]) drop[j++]=p;
        else { keep[i++]=p; used[k]=1; }
    }
    PrintList(keep,i);
    PrintList(drop,j);
}
```

读入地址 addr 后给 `a[addr].key` 和 `a[addr].next` 赋值，调用 `SplitList(h)`。只沿头地址可达的链走，绝对值首次出现的留下。

[[数据结构实验题#1.1 约瑟夫环|1.1 约瑟夫环]] 要输出**所有出列者**。编号 1 到 n，prev 始终指向报 1 者的前驱。从 n 开始前进 p−1 步，输出并删除其后继。原题规模可以用下面的 $O(n^2)$ 模拟，递推版见实验题。

```cpp
void Joseph(int n,int p)
{
    static int next[MAXN];
    int i,prev=n,left;
    for (i=1;i<=n;i++) next[i]=i%n+1;
    for (left=n;left>0;left--) {
        for (i=0;i<(p-1)%left;i++) prev=next[prev];
        cout << next[prev];
        next[prev]=next[next[prev]];
        cout << (left==1 ? '\n' : ' ');
    }
}
```

- [ ] 用 `7 3` 写出 `3 6 2 7 5 1 4`。若只问最后一人，答案从 0 开始，人数从 2 增到 n，反复执行 `ans=(ans+p)%size`，最后加一。

## 05 后缀式和栈模拟

[[数据结构实验题#2.0 后缀表达式求值|2.0 后缀表达式求值]] · [[数据结构#3.2 栈的应用举例]]。把整段字符串当作一个记号读。负数 `-3` 是操作数。遇算符先弹右边 b，再弹左边 a。直接调用 `Postfix();` 读到 #。手写数组栈时，栈空时 top 为 0，压入写 `s[top++]=x`，弹出写 `x=s[--top]`。

```cpp
void Postfix(void)
{
    stack<LL> s;
    string t;
    while (cin >> t && t!="#") {
        if (t!="+" && t!="-" && t!="*" && t!="/") {
            istringstream input(t);   // 把整个记号转成整数，保留负号
            LL x;
            if (!(input >> x)) break;
            s.push(x);
            continue;
        }
        if (s.size()<2) break;        // 报错时还需要原栈顶
        LL b=s.top(); s.pop();
        LL a=s.top(); s.pop();
        if (t=="+") s.push(a+b);
        else if (t=="-") s.push(a-b);
        else if (t=="*") s.push(a*b);
        else {
            if (!b) { cout << "Error: " << a << "/0\n"; return; }
            s.push(a/b);
        }
    }
    if (t=="#" && s.size()==1) cout << s.top() << '\n';
    else cout << "Expression Error: " << (s.empty()?0:s.top()) << '\n';
}
```

- [ ] `8 3 - 0 / #` 输出 `Error: 5/0`。`8 3 #` 剩两个数，输出 `Expression Error: 3`。
- [[数据结构实验题#2.4 栈操作的合法性|2.4 栈操作的合法性]] 只要高度，S 加一，X 减一，任何前缀都要在 0 到 m 之间，最后必须为零。[[数据结构实验题#2.1 彩虹瓶|2.1 彩虹瓶]] 要真的存颜色。直接装入一箱后，用 while 连续弹出恰好需要的颜色。判失败后也要读完本组。

> [!tip]- STL 选写 · 2.1 彩虹瓶
> 读入 n、m、k 后，执行 `while (k--) cout << (Rainbow(n,m) ? "YES\n" : "NO\n");`。每次调用使用一个新栈。
>
> ```cpp
> bool Rainbow(int n,int m)
> {
>     stack<int> shelf;
>     int need=1;
>     bool ok=true;
>     for (int i=0;i<n;i++) {
>         int x;
>         cin >> x;
>         if (!ok) continue;            // 仍读完本组
>         if (x==need) {
>             need++;
>             while (!shelf.empty() && shelf.top()==need) {
>                 shelf.pop();
>                 need++;
>             }
>         } else if ((int)shelf.size()==m) ok=false;
>         else shelf.push(x);
>     }
>     return ok && need==n+1;
> }
> ```

## 06 队列与回溯

[[数据结构实验题#1.3 机器翻译|1.3 机器翻译]] · [[数据结构#3.4 队列]]。队列管先后，标记管是否存在。单词编号 0 到 1000，容量至多 1001。循环队列多留一格，front==rear 判空，rear 再走一步碰到 front 判满。

```cpp
int Misses(int word[],int n,int cap)
{
    int q[1002],in[1001]={0},front=0,rear=0;
    int i,x,count=0,size=cap+1;
    if (cap==0) return n;
    for (i=0;i<n;i++) {
        x=word[i];
        if (in[x]) continue;
        count++;
        if ((rear+1)%size==front) {
            in[q[front]]=0;
            front=(front+1)%size;
        }
        q[rear]=x;
        rear=(rear+1)%size;
        in[x]=1;
    }
    return count;
}
```

> [!tip]- STL 选写 · 1.3 用 queue 管理缓存
> 读入容量 m、单词数 n 后直接输出 `Misses_STL(n,m)`。边读边处理，命中时不移动单词。
>
> ```cpp
> int Misses_STL(int n,int cap)
> {
>     queue<int> q;
>     bool in[1001]={false};
>     int x,miss=0;
>     for (int i=0;i<n;i++) {
>         cin >> x;
>         if (in[x]) continue;
>         miss++;
>         if (cap==0) continue;
>         if ((int)q.size()==cap) {
>             in[q.front()]=false;
>             q.pop();
>         }
>         q.push(x);
>         in[x]=true;
>     }
>     return miss;
> }
> ```

- [ ] 容量 2，读 `1 2 1 3 1`，查外存 4 次。第三次读入的 1 命中但不改变队首。[[数据结构实验题#2.2 银行业务队列简单模拟|2.2 银行业务队列简单模拟]] 分成两个队列，按 A、A、B 顺序各自判空取人，直到两队都空。
- [[数据结构实验题#2.3 求解迷宫从入口到出口的路径|2.3 求解迷宫从入口到出口的路径]] 令 len=0，调用 `Search(1,1,n)`，按右、下、左、上找第一条路径。成功输出 path 的前 len 对坐标，失败输出 NO。进入时标记并记录坐标，成功立即返回，失败撤销。若改求最少步数，换到 [[#12 图的 DFS 与 BFS]]。

```cpp
typedef struct { int x,y; } Pos;
Pos path[225];
int maze[15][15],len;
int Search(int x,int y,int n)
{
    int dx[]={0,1,0,-1},dy[]={1,0,-1,0},k;
    if (x<0 || x>=n || y<0 || y>=n || maze[x][y]) return 0;
    maze[x][y]=1;
    path[len].x=x; path[len].y=y; len++;
    if (x==n-2 && y==n-2) return 1;
    for (k=0;k<4;k++)
        if (Search(x+dx[k],y+dy[k],n)) return 1;
    len--; maze[x][y]=0;
    return 0;
}
```

> [!tip]- STL 选写 · 2.2 两个窗口排队
> 读完人数 n 后调用 `Bank(n);`。`Serve` 用引用修改原队列和空格标记。某窗口空了就跳过它。
>
> ```cpp
> void Serve(queue<int> &q,bool &first)
> {
>     if (q.empty()) return;
>     if (!first) cout << ' ';
>     cout << q.front();
>     q.pop();
>     first=false;
> }
> void Bank(int n)
> {
>     queue<int> a,b;
>     bool first=true;
>     for (int i=0;i<n;i++) {
>         int x;
>         cin >> x;
>         if (x%2) a.push(x);
>         else b.push(x);
>     }
>     while (!a.empty() || !b.empty()) {
>         Serve(a,first);
>         Serve(a,first);
>         Serve(b,first);
>     }
>     cout << '\n';
> }
> ```

## 07 稀疏矩阵与中心扩展

[[数据结构实验题#3.0 稀疏矩阵加法|3.0 稀疏矩阵加法]] 和 1.6 的区别在于相加时不能丢掉单独出现的坐标。按 [[数据结构#5.3 矩阵的压缩存储]] 的三元组表示，两个输入均按行、列升序。c 至少留 m+n 项，先打印 Add 返回的项数，再逐项输出。只扫一遍，时间 $O(m+n)$。

```cpp
typedef struct { int i,j; LL e; } Triple;
int Earlier(Triple a,Triple b)
{
    return a.i<b.i || (a.i==b.i && a.j<b.j);
}
int Add(Triple a[],int m,Triple b[],int n,Triple c[])
{
    int i=0,j=0,k=0;
    while (i<m && j<n) {
        if (Earlier(a[i],b[j])) c[k++]=a[i++];
        else if (Earlier(b[j],a[i])) c[k++]=b[j++];
        else {
            c[k]=a[i++];
            c[k].e+=b[j++].e;
            if (c[k].e!=0) k++;
        }
    }
    while (i<m) c[k++]=a[i++];
    while (j<n) c[k++]=b[j++];
    return k;
}
int Palindrome(const string &s)
{
    int i,d,l,r,n=(int)s.size(),best=0;
    for (i=0;i<n;i++)
        for (d=0;d<=1;d++) {
            l=i; r=i+d;
            while (l>=0 && r<n && s[l]==s[r]) { l--; r++; }
            if (r-l-1>best) best=r-l-1;
        }
    return best;
}
```

- [ ] 同一坐标加 5 再加 −5，只输出 0。[[数据结构实验题#3.2 三元组顺序表表示的稀疏矩阵转置运算Ⅰ|3.2 三元组顺序表表示的稀疏矩阵转置运算Ⅰ]] 快速转置时先统计原矩阵各列项数 num。零基下令 pos[0]=0，后续 pos[j]=pos[j-1]+num[j-1]。顺扫原表，原列 j 的项交换行列后写到 pos[j]，再把 pos[j] 加一。[[数据结构实验题#3.3 矩阵A乘以B|3.3 矩阵A乘以B]] 检查 A 列数等于 B 行数，每格单独清零后做点积。
- [[数据结构实验题#3.1 最长对称子串|3.1 最长对称子串]] 输入 `a  a`，中间两个空格，最长长度 4。只从字符中心扩展会漏掉偶数长度。

## 08 KMP 的两次回退

[[数据结构实验题#3.4 【模板】KMP字符串匹配|3.4 【模板】KMP字符串匹配]] · [[数据结构#4.3.2 KMP 算法]]。按教材从 1 编号。调用 `string S,T; cin >> S >> T; KMP(S,T);`。函数给两个串各加一个占位字符，下标 1 才是正文。j 是下一位待比较的位置。失配只退 j，整串命中后退到 next[m+1]。实验要输出前 i 个字符的最长相等真前后缀长度，即 `next[i+1]-1`。例如 aaa 的 next 为 0、1、2、3，命中后 j 回到 3，已匹配的两个 a 仍有效。

```cpp
/* T[1..m]，额外求 next[m+1]，完整匹配后继续用它 */
void GetNext(const string &T,int m,vector<int> &next)
{
    int i=1,j=0;
    next[1]=0;
    while (i<=m) {
        if (j==0 || T[i]==T[j]) {
            i++; j++; next[i]=j;
        } else j=next[j];
    }
}
void KMP(string S,string T)
{
    int n=(int)S.size(),m=(int)T.size(),i=1,j=1;
    S=" "+S;
    T=" "+T;
    vector<int> next(m+2);
    if (!m) return;
    GetNext(T,m,next);
    while (i<=n) {
        if (j==0 || S[i]==T[j]) { i++; j++; }
        else j=next[j];
        if (j==m+1) {
            cout << i-m << '\n';
            j=next[j];
        }
    }
    for (i=1;i<=m;i++) cout << next[i+1]-1 << (i==m?'\n':' ');
}
```

- [ ] `aaaaa` 匹配 `aaa`，命中 1、2、3，每个位置单独一行，再输出 `0 1 2`。若只找到一次，先查成功后有没有把 j 错清零。

## 09 后序加中序建树

[[数据结构实验题#4.0 根据后序和中序遍历输出前序遍历|4.0 根据后序和中序遍历输出前序遍历]] → [[数据结构实验题#4.3 树的遍历|4.3 树的遍历]] · [[数据结构#6.3 遍历二叉树及其应用]]。两题共用建树函数。假定结点值互异且遍历合法。每次传入两段的起始地址和长度。中序根下标 k 就是左子树长度，右后序从 post+k 起，右中序从 in+k+1 起。单链树逐层找根最坏为 $O(n^2)$。

**跟算一次**　后序 `4 2 3 1`，中序 `4 2 1 3`。后序最后的 1 是根。中序里根左边有两个结点，所以左子树后序是 `4 2`，右子树后序是 `3`。先看根再递归得 `1 2 4 3`，逐层出队得 `1 2 3 4`。

**4.3 可直接运行**　`BiTree` 已经是指针类型。队列里存结点指针，出队后才能沿指针找到孩子。先入左再入右，同层就从左往右输出。

```cpp
#include <iostream>
#include <cstdlib>
#include <queue>
using namespace std;

typedef struct BiTNode {
    int data;
    struct BiTNode *lchild,*rchild;
} BiTNode,*BiTree;

BiTree Build(int post[],int in[],int n)
{
    BiTree T;
    int k=0;
    if (n==0) return NULL;
    while (in[k]!=post[n-1]) k++;
    T=(BiTree)malloc(sizeof(BiTNode));
    if (!T) exit(EXIT_FAILURE);
    T->data=post[n-1];
    T->lchild=Build(post,in,k);
    T->rchild=Build(post+k,in+k+1,n-k-1);
    return T;
}
void PreOrder(BiTree T)
{
    if (!T) return;
    cout << ' ' << T->data;
    PreOrder(T->lchild);
    PreOrder(T->rchild);
}
void LevelOrder(BiTree T)
{
    if (!T) return;                 // 空树没有结点可输出
    queue<BiTree> q;
    q.push(T);                      // 根先入队
    bool first=true;
    while (!q.empty()) {
        BiTree cur=q.front();       // 先保存队头指针
        q.pop();                    // 再删除队头
        if (!first) cout << ' ';    // 只在两个值之间加空格
        first=false;
        cout << cur->data;
        if (cur->lchild) q.push(cur->lchild);
        if (cur->rchild) q.push(cur->rchild);
    }
}
void Destroy(BiTree T)
{
    if (!T) return;
    Destroy(T->lchild);
    Destroy(T->rchild);
    free(T);
}
int main()
{
    int n;
    if (!(cin >> n)) return 0;
    if (n<=0) { cout << '\n'; return 0; }
    int *post=(int *)malloc(n*sizeof(int));
    int *in=(int *)malloc(n*sizeof(int));
    if (!post || !in) {
        free(post);
        free(in);
        return 1;
    }
    for (int i=0;i<n;i++) cin >> post[i];
    for (int i=0;i<n;i++) cin >> in[i];
    BiTree T=Build(post,in,n);
    LevelOrder(T);
    cout << '\n';
    Destroy(T);
    free(post);
    free(in);
    return 0;
}
```

- [ ] **改做 4.0**　只把 `LevelOrder(T);` 换成 `cout << "Preorder:"; PreOrder(T);`。保留下一行换行。用上面的例子，4.0 输出 `Preorder: 1 2 4 3`，4.3 输出 `1 2 3 4`。再试单结点和全左链。
- [[数据结构实验题#4.1 列出叶结点|4.1 列出叶结点]] 已给孩子编号，从未当过孩子的就是根。层序出队时仅在左右皆空时输出编号。[[数据结构实验题#5.3 小字辈|5.3 小字辈]] 根深度为 1，先算深度，再按编号升序找最深一辈。

> [!tip]- 手写对照 · 数组队列
> 复用 01 的 MAXN 和 09 的 BiTree。把主函数中的遍历调用换成 `LevelOrderArray(T);`。`f` 指向队头，`r` 指向下一处空位。
>
> ```cpp
> void LevelOrderArray(BiTree T)
> {
>     static BiTree q[MAXN];
>     int f=0,r=0;
>     if (T) q[r++]=T;
>     while (f<r) {
>         T=q[f++];
>         if (f>1) cout << ' ';
>         cout << T->data;
>         if (T->lchild) q[r++]=T->lchild;
>         if (T->rchild) q[r++]=T->rchild;
>     }
> }
> ```

## 10 完全树、镜像与搜索树

[[数据结构实验题#4.4 完全二叉树的层序遍历|4.4 完全二叉树的层序遍历]] 已知完全树形状。数组从 1 开始，沿左、右、根的顺序把后序值填回对应编号，顺读就是层序。[[数据结构实验题#5.4 是否完全二叉搜索树|5.4 是否完全二叉搜索树]] 需要判断树形，队列里保留空孩子，首个空位后不应再出现实结点。

```cpp
void FillPost(int u,int n,int post[],int &k,int a[])
{
    if (u>n) return;
    FillPost(2*u,n,post,k,a);
    FillPost(2*u+1,n,post,k,a);
    a[u]=post[k++];
}
int Complete(BiTree T)
{
    queue<BiTree> q;
    bool gap=false;
    q.push(T);
    while (!q.empty()) {
        BiTree cur=q.front();
        q.pop();
        if (!cur) { gap=true; continue; }
        if (gap) return 0;
        q.push(cur->lchild);  // 两个位置都入队，不能照抄 09 的非空判断
        q.push(cur->rchild);
    }
    return 1;
}
```

- [ ] a 留 n+1 格，令 `int k=0;`，调用 `FillPost(1,n,post,k,a);`。后序 `4 5 2 3 1` 应填出 `1 2 3 4 5`。Complete 用 NULL 标空，最多进队 2n+1 次。普通层序只入队实结点，判完全树必须保留空位。
- [[数据结构实验题#4.2 顺序存储的二叉树的最近的公共祖先问题|4.2 顺序存储的二叉树的最近的公共祖先问题]] 顺序树先按输入顺序判空，再让较大编号反复除以 2。[[数据结构实验题#5.5 交换二叉树中每个结点的左孩子和右孩子|5.5 交换二叉树中每个结点的左孩子和右孩子]] 先序串中的 # 也要消耗一个字符。镜像前后的中序互为逆序。
- [[数据结构实验题#5.1 笛卡尔树|5.1 笛卡尔树]] 检查 k1 的中序严格递增，k2 逐边父小于子。[[数据结构实验题#5.4 是否完全二叉搜索树|5.4 是否完全二叉搜索树]] 插入方向是**左大右小**。[[数据结构实验题#8.3 是否同一棵二叉搜索树|8.3 是否同一棵二叉搜索树]] 必须比较相同位置的键和空位，两棵树中序一样仍可能长得不同。

## 11 小根堆与最优合并

[[数据结构实验题#5.2 修理牧场|5.2 修理牧场]] · [[数据结构#6.6 赫夫曼树及其应用]]。倒着想切木头，每次合并两块最短的，付一次合并后的长度，再推回堆。把长度放在 h[1..n]。删第一次堆顶后，第二小值就在根上。把合并值直接写回根，再下沉一次即可。

```cpp
void Down(LL h[],int i,int n)
{
    LL x=h[i];
    int j;
    for (j=2*i;j<=n;j*=2) {
        if (j<n && h[j+1]<h[j]) j++;
        if (x<=h[j]) break;
        h[i]=h[j]; i=j;
    }
    h[i]=x;
}
LL MergeCost(LL h[],int n)
{
    int i;
    LL x,sum=0;
    for (i=n/2;i>=1;i--) Down(h,i,n);
    while (n>1) {
        x=h[1]; h[1]=h[n--];
        Down(h,1,n);
        h[1]+=x;    /* 第二小值已在堆顶 */
        sum+=h[1];
        Down(h,1,n);
    }
    return sum;
}
```

- [ ] 长度 2、3、4，先花 5，再花 9，合计 14。只有一段时答案 0。如果下沉时选大孩子并维护大根堆，先合并 4 和 3，结果变成 16。

> [!tip]- STL 选写 · 5.2 用优先队列合并木段
> 沿用 h[1..n]。greater 让最短木段先出队。top 只取值，pop 才删除。两次取最小值、一次放回，和手写堆逐轮对应。
>
> ```cpp
> #include <queue>
> #include <vector>
> #include <functional>
> LL MergeCost_STL(const LL h[],int n)
> {
>     priority_queue<LL, vector<LL>, greater<LL> > q;
>     LL sum=0,x,y;
>     for (int i=1;i<=n;i++) q.push(h[i]);
>     while (q.size()>1) {
>         x=q.top(); q.pop();
>         y=q.top(); q.pop();
>         sum+=x+y;
>         q.push(x+y);
>     }
>     return sum;
> }
> ```

## A 卷　第一天闭卷

只看题面。前 55 分钟写程序，最后 15 分钟回测。每道题先记你认为最容易错的一行，做完再展开。

- [ ] 10 分钟　[[数据结构实验题#9.4 统计工龄|9.4 统计工龄]]
- [ ] 20 分钟　[[数据结构实验题#2.1 彩虹瓶|2.1 彩虹瓶]]
- [ ] 25 分钟　[[数据结构实验题#4.1 列出叶结点|4.1 列出叶结点]]

> [!success]- 交卷后检查
> 9.4 用 0、50、50 测桶边界，应输出两行 `0:1` 和 `50:2`。
> 2.1 容量 1，先来 3、2、1 应失败，再来 2、1、3 应成功。两组一起跑，检验是否读完上一组。
> 4.1 结点 1 为根，左为 2、右为 0，两个孩子均为叶子，输出 `2 0`。别按编号排序。

# 第二天　图、查找与排序

## 12 图的 DFS 与 BFS

[[数据结构实验题#6.0 列出连通集|6.0 列出连通集]] · [[数据结构#7.3 图的遍历]]。第一步先看有向还是无向。下列模板按 0 到 n−1 编号，先调 `InitGraph(n)`，每条弧调 `AddArc(u,v,0,0)`，无向边反向再加一次。6.0、6.1 要求小编号优先，改调 `AddOrdered(u,v)`。head 存第一条弧的下标，next 串起同一顶点的出边。有序插入适合这两题的小边数，六度空间用普通头插。

```cpp
typedef struct { int to,w,fee,next; } Arc;
Arc edge[2*MAXN];
int head[MAXN],tot,dist[MAXN],seq[MAXN],cnt;
void InitGraph(int n)
{
    int i;
    for (i=0;i<n;i++) head[i]=-1;
    tot=0; cnt=0;
}
void AddArc(int u,int v,int w,int fee)
{
    int p=tot++;
    edge[p].to=v; edge[p].w=w; edge[p].fee=fee;
    edge[p].next=head[u]; head[u]=p;
}
/* 小编号优先时，用有序插入替换普通头插 */
void AddOrdered(int u,int v)
{
    int *p=&head[u];
    while (*p!=-1 && edge[*p].to<v) p=&edge[*p].next;
    edge[tot].to=v; edge[tot].next=*p;
    *p=tot++;
}
void Reset(int n)
{
    int i;
    for (i=0;i<n;i++) dist[i]=-1;
    cnt=0;
}
void DFS(int u)
{
    int p,v;
    dist[u]=0; seq[cnt++]=u;
    for (p=head[u];p!=-1;p=edge[p].next) {
        v=edge[p].to;
        if (dist[v]==-1) DFS(v);
    }
}
void BFS(int s,int limit)
{
    static int q[MAXN];
    int f=0,r=0,u,v,p;
    dist[s]=0; q[r++]=s;
    while (f<r) {
        u=q[f++]; seq[cnt++]=u;
        if (dist[u]==limit) continue;
        for (p=head[u];p!=-1;p=edge[p].next) {
            v=edge[p].to;
            if (dist[v]!=-1) continue;
            dist[v]=dist[u]+1;
            q[r++]=v;
        }
    }
}
```

- [ ] 手画边 0–1、0–2、1–3，另加孤立点 4。从 0 开始 DFS 得 0、1、3、2。BFS 得 0、1、2、3。先 Reset(n)，从小到大扫描，遇到 dist[u]==-1 就记下当前 cnt，再调 DFS(u)，只输出 seq 中新增的一段。换 BFS 前再 Reset(n)，同样补扫并调用 BFS(u,-1)。同一轮各分量之间不要重置。
- [[数据结构实验题#6.1 图深度优先遍历|6.1 图深度优先遍历]] 只建单向边，按顺序补扫未访问点。[[数据结构实验题#6.2 路径判断|6.2 路径判断]] 只跑一遍 `Reset(n); BFS(i,-1);`，看 `dist[j]!=-1`。[[数据结构实验题#6.4 六度空间|6.4 六度空间]] 则每个起点都重置距离，调用 `Reset(n); BFS(s,6);`，统计距离非负的点，包含自己。原题从 1 编号，存边时减一、输出时加一。

> [!tip]- STL 选写 · 6.0 用 vector 存邻居，queue 做 BFS
> 独立使用，读完顶点数 n 和无向边数 m 后调用 `Components(n,m);`。先排序，再遍历。每轮只清一次标记，孤立点也要单独输出。
>
> ```cpp
> vector<int> g[MAXN];
> bool seen[MAXN];
>
> void VisitDFS(int u)
> {
>     seen[u]=true;
>     cout << u << ' ';
>     for (int i=0;i<(int)g[u].size();i++) {
>         int v=g[u][i];
>         if (!seen[v]) VisitDFS(v);
>     }
> }
> void VisitBFS(int s)
> {
>     queue<int> q;
>     seen[s]=true;
>     q.push(s);
>     while (!q.empty()) {
>         int u=q.front();
>         q.pop();
>         cout << u << ' ';
>         for (int i=0;i<(int)g[u].size();i++) {
>             int v=g[u][i];
>             if (seen[v]) continue;
>             seen[v]=true;            // 入队时标记，避免重复入队
>             q.push(v);
>         }
>     }
> }
> void Components(int n,int m)
> {
>     for (int i=0;i<n;i++) g[i].clear();
>     while (m--) {
>         int u,v;
>         cin >> u >> v;
>         g[u].push_back(v);
>         g[v].push_back(u);
>     }
>     for (int i=0;i<n;i++) sort(g[i].begin(),g[i].end());
>     for (int pass=0;pass<2;pass++) {
>         fill(seen,seen+n,false);
>         for (int i=0;i<n;i++) {
>             if (seen[i]) continue;
>             cout << "{ ";
>             if (pass==0) VisitDFS(i);
>             else VisitBFS(i);
>             cout << "}\n";
>         }
>     }
> }
> ```

## 13 并查集与最小生成树

[[数据结构实验题#6.5 公路村村通|6.5 公路村村通]] · [[数据结构#7.4.3 最小生成树]]。问“连起来最少多少钱”时，按边权递增选连接不同集合的边。问“从一个点出发到另一个点”转到 15。这里顶点从 1 开始，边放在 e[0..m-1]。sort 的比较函数只回答“前者是否排在后者之前”。相等时返回 false，不能写 <=。

```cpp
typedef struct { int u,v,w; } Edge;
int parent[MAXN];
int Find(int x)
{
    if (parent[x]!=x) parent[x]=Find(parent[x]);
    return parent[x];
}
bool CmpEdge(const Edge &a,const Edge &b)
{
    return a.w<b.w;
}
LL Kruskal(Edge e[],int n,int m)
{
    int i,x,y,count=0;
    LL sum=0;
    for (i=1;i<=n;i++) parent[i]=i;
    sort(e,e+m,CmpEdge);
    for (i=0;i<m && count<n-1;i++) {
        x=Find(e[i].u); y=Find(e[i].v);
        if (x==y) continue;
        parent[x]=y; count++; sum+=e[i].w;
    }
    return count==n-1 ? sum : -1;
}
```

- [ ] 三角形边权 1、2、4，结果 3。再添孤立点，结果 −1。[[数据结构实验题#6.3 一笔画|6.3 一笔画]] 只判断一笔画时无需排序，统计度数并合并端点。一般欧拉迹判定要求所有非零度顶点连通，奇度点有 0 或 2 个。原代码检查全部顶点，遇到孤立点需按题意区分。

## 14 拓扑判环与最短工期

[[数据结构实验题#7.1 任务调度的合理性|7.1 任务调度的合理性]] → [[数据结构实验题#7.4 最短工期|7.4 最短工期]] · [[数据结构#7.5.1 拓扑排序]] · [[数据结构#7.5.2 关键路径]]。如果任务 i 依赖 d，就从 d 连向 i。源点入度为 0。一个任务等齐所有前置才能开始，所以更新用 max。返回值是处理点数，引用参数 finish 带回最早完工时间，结点从 0 开始。

```cpp
int Schedule(int n,LL &finish)
{
    vector<int> indeg(n,0);
    vector<LL> ve(n,0);
    queue<int> q;
    int done=0;
    finish=0;
    for (int p=0;p<tot;p++) indeg[edge[p].to]++;
    for (int i=0;i<n;i++) if (!indeg[i]) q.push(i);
    while (!q.empty()) {
        int u=q.front();
        q.pop();
        done++;                     // 队列清空后，用出队总数判环
        finish=max(finish,ve[u]);
        for (int p=head[u];p!=-1;p=edge[p].next) {
            int v=edge[p].to;
            ve[v]=max(ve[v],ve[u]+edge[p].w);
            if (--indeg[v]==0) q.push(v);
        }
    }
    return done;
}
```

先按 12 初始化图，调用 `AddArc(u,v,w,0)`。再写 `LL finish; int done=Schedule(n,finish);`。7.1 编号减一、权写 0，输出 done==n 的整数值。7.4 保留零基编号和时长，若 done<n 输出 Impossible，否则输出 finish。

- [ ] 0→2 用 5，1→2 用 8，2→3 用 3。只有 2 的入度从 2 降到 0 才能入队，最终完成时间为 11。再加 3→2 就成环。

## 15 距离优先、费用次之

[[数据结构实验题#7.3 旅游规划|7.3 旅游规划]] · [[数据结构#7.6.1 单源点最短路径（Dijkstra 算法）]]。道路长度与费用都非负。用 AddArc(u,v,len,fee) 建图。Better 先比距离，距离相等才比较费用。选点和松弛都按同一规则。下面用邻接表存边、顺扫选点，时间 $O(V^2+E)$。

```cpp
LL d[MAXN],cost[MAXN];
int Better(LL x,LL y,LL a,LL b)
{
    return x<a || (x==a && y<b);
}
void Dijkstra(int n,int s)
{
    static int used[MAXN];
    int i,j,u,v,p;
    LL x,y;
    for (i=0;i<n;i++) { used[i]=0; d[i]=cost[i]=INF; }
    d[s]=cost[s]=0;
    for (i=0;i<n;i++) {
        u=-1;
        for (j=0;j<n;j++)
            if (!used[j] && (u<0 || Better(d[j],cost[j],d[u],cost[u]))) u=j;
        if (u<0 || d[u]==INF) break;
        used[u]=1;
        for (p=head[u];p!=-1;p=edge[p].next) {
            v=edge[p].to;
            x=d[u]+edge[p].w; y=cost[u]+edge[p].fee;
            if (Better(x,y,d[v],cost[v])) { d[v]=x; cost[v]=y; }
        }
    }
}
```

- [ ] 无向边录入两次。若候选为 (3,10)、(3,3)、(4,1)，保留 (3,3)。把第三条距离改为 2，即使费用改成 99 也要选它。输出 `d[target]` 与 `cost[target]`。

## 16 Floyd 与图中心

[[数据结构实验题#7.2 哈利·波特的考试|7.2 哈利·波特的考试]] · [[数据结构#7.6.2 每一对顶点间的最短路径（Floyd 算法）]]。可以任选起点，且顶点少，就一次算完所有点对距离。预先建 n 阶矩阵，用 01 的 INF，对角线为 0，其他格先置 INF。无向重边取较小者。

```cpp
LL D[105][105];
int Center(int n,LL &best)
{
    int i,j,k,who=-1;
    LL far;
    best=INF;
    for (k=0;k<n;k++)
        for (i=0;i<n;i++)
            for (j=0;j<n;j++)
                if (D[i][k]!=INF && D[k][j]!=INF &&
                    D[i][k]+D[k][j]<D[i][j])
                    D[i][j]=D[i][k]+D[k][j];
    for (i=0;i<n;i++) {
        far=0;
        for (j=0;j<n;j++) if (D[i][j]>far) far=D[i][j];
        if (far<best) { best=far; who=i; }
    }
    return who;
}
```

- [ ] 编号 1–2–3 的链，边权 2、3，最远距离分别为 5、3、5，输出 `2 3`。调用 `LL best; int who=Center(n,best);`，函数返回零基编号，输出要加一。who 为 −1 则只输出 0。循环的 k 放最外层，平局不更新。

## 17 账号与平方探测

[[数据结构实验题#8.1 QQ帐户的申请与登陆|8.1 QQ帐户的申请与登陆]] · [[数据结构#9.3 哈希表]]。用链地址法。号码用 LL，密码用 string。按 `h=qq%P` 找桶，沿 next 比较完整号码。申请时若找到就输出 ERROR: Exist，否则头插并输出 New: OK。登录时先判空，再用 == 比密码，分别输出 ERROR: Not Exist、ERROR: Wrong PW 或 Login: OK。

> [!tip]- STL 选写 · 8.1 用 map 管理账号
> 读完操作数 n 后调用 Accounts(n)。登录用 find，直接读取 db[id] 会把未注册账号插入表中。8.4 要求输出具体槽号，仍需手写平方探测。
>
> ```cpp
> #include <map>
> #include <string>
> void Accounts(int n)
> {
>     map<LL,string> db;
>     map<LL,string>::iterator it;
>     char op;
>     LL id;
>     string pw;
>     while (n--) {
>         cin >> op >> id >> pw;
>         it=db.find(id);
>         if (op=='N') {
>             if (it!=db.end()) cout << "ERROR: Exist\n";
>             else {
>                 db[id]=pw;
>                 cout << "New: OK\n";
>             }
>         } else if (it==db.end()) cout << "ERROR: Not Exist\n";
>         else if (it->second==pw) cout << "Login: OK\n";
>         else cout << "ERROR: Wrong PW\n";
>     }
> }
> ```

[[数据结构实验题#8.4 字符串关键字的散列映射|8.4 字符串关键字的散列映射]] 要输出**确切槽号**。取末三位，A 映射为 0。按原地址、正 1、负 1、正 4、负 4 依次试探。

```cpp
string tab[20005];
int PutKey(const string &s,int p)
{
    int i=(int)s.size()-3,h=0,d,x,step;
    if (i<0) i=0;
    for (;i<(int)s.size();i++) h=(h*32+s[i]-'A')%p;
    for (d=0;d<p;d++) {
        step=(int)((LL)d*d%p);
        x=(h+step)%p;
        if (tab[x].empty() || tab[x]==s) break;
        x=(h-step+p)%p;
        if (tab[x].empty() || tab[x]==s) break;
    }
    if (d==p) return -1;
    tab[x]=s;
    return x;
}
```

- [ ] 令 `int p=7;`，用 `fill(tab,tab+p,string());` 清空表，依次放 A、H、A，结果 0、1、0。比较的是完整关键字，重复键不新占格。

## 18 排序、分类与名次

[[数据结构实验题#9.1 排序|9.1 排序]] 只求升序结果时写 `sort(a,a+n);`，右端 a+n 不参与排序。若要求归并，用两个指针合并有序段。[[数据结构实验题#9.4 统计工龄|9.4 统计工龄]] 工龄范围只有 0 到 50，直接开 51 个桶计数。[[数据结构实验题#9.2 德才论|9.2 德才论]] 先淘汰不达标者，分类优先于类内比较。

```cpp
void MergeSort(LL a[],LL tmp[],int l,int r)
{
    int m=l+(r-l)/2,i=l,j=m,k=l;
    if (r-l<=1) return;
    MergeSort(a,tmp,l,m);
    MergeSort(a,tmp,m,r);
    while (i<m && j<r) tmp[k++]=a[i]<=a[j]?a[i++]:a[j++];
    while (i<m) tmp[k++]=a[i++];
    while (j<r) tmp[k++]=a[j++];
    for (i=l;i<r;i++) a[i]=tmp[i];
}
typedef struct { string id; int de,cai,group; } Student;
int Category(int de,int cai,int l,int h)
{
    if (de<l || cai<l) return -1;
    if (de>=h && cai>=h) return 0;
    if (de>=h) return 1;
    if (de>=cai) return 2;
    return 3;
}
bool CmpStudent(const Student &a,const Student &b)
{
    if (a.group!=b.group) return a.group<b.group;
    if (a.de+a.cai!=b.de+b.cai) return a.de+a.cai>b.de+b.cai;
    if (a.de!=b.de) return a.de>b.de;
    return a.id<b.id;
}
```

- [ ] a 和 tmp 都用 LL 数组，调用 `MergeSort(a,tmp,0,n)`。德才论先用 Category 计算 group，只留非负类，共 k 人。数组用 `sort(v,v+k,CmpStudent)`，若用 `vector<Student> v;` 和 `v.push_back(x);` 收集达标者，则用 `sort(v.begin(),v.end(),CmpStudent)`，依次比较类别、总分、德分和考号。
- [[数据结构实验题#9.5 PAT排名汇总|9.5 PAT排名汇总]] 先按考点再按全体，各跑一次下面的函数。考号存字符串可保留前导零。考号影响输出顺序，同分仍同名次。

```cpp
typedef struct { string id; int score,site,local,all; } Row;
bool CmpRow(const Row &a,const Row &b)
{
    if (a.score!=b.score) return a.score>b.score;
    return a.id<b.id;
}
void RankRows(Row a[],int n,int local)
{
    int i,rank=0;
    sort(a,a+n,CmpRow);
    for (i=0;i<n;i++) {
        if (!i || a[i].score!=a[i-1].score) rank=i+1;
        if (local) a[i].local=rank;
        else a[i].all=rank;
    }
}
```

**验算**　90、90、80 得到 1、1、3。调用 `RankRows(siteRows,m,1)` 后把本考点记录追加到总表，最后 `RankRows(allRows,n,0)`，别把本地排名覆盖。

## 19 中间状态再做一轮

[[数据结构实验题#9.3 插入排序还是堆排序|9.3 插入排序还是堆排序]] 先找最长非降前缀，检查其余后缀是否与原数组相同。若相同，尝试再插入一项。否则按堆排序思路确定未排序区间。两函数均从 0 编号。插入前确认 p<n，大根堆的左孩子是 2i+1。题目保证结果唯一。重复最大值时仅用堆顶大小分界可能出错，拿不准就从原数组建堆、逐轮对照。

```cpp
void InsertOne(int a[],int p)
{
    int x=a[p];
    while (p>0 && a[p-1]>x) {
        a[p]=a[p-1]; p--;
    }
    a[p]=x;
}
void HeapOne(int a[],int n)
{
    int i=0,j=1,x;
    if (n<2) return;
    x=a[n-1]; a[n-1]=a[0]; n--;
    while (j<n) {
        if (j+1<n && a[j+1]>a[j]) j++;
        if (a[j]<=x) break;
        a[i]=a[j]; i=j; j=2*i+1;
    }
    a[i]=x;
}
```

- [ ] `1 3 4 2 5` 调用 `InsertOne(a,3)` 后得到 `1 2 3 4 5`。`9 6 7 1 3` 有效堆长 5，调用 `HeapOne(a,5)` 后得到 `7 6 3 1 9`。输出首行分别为 `Insertion Sort` 和 `Heap Sort`。

## B 卷　第二天闭卷

- [ ] 10 分钟　[[数据结构实验题#8.2 二分查找|8.2 二分查找]]，额外写一版找最后一个不大于目标的位置。
- [ ] 20 分钟　[[数据结构实验题#7.4 最短工期|7.4 最短工期]]，先画图再写入度。
- [ ] 25 分钟　[[数据结构实验题#9.5 PAT排名汇总|9.5 PAT排名汇总]]，先试两个考点同分。
- [ ] 15 分钟　检查极端数据和输出，多组输入连着跑。

> [!success]- 交卷后检查
> 8.2 找最后一个不大于 key 的位置，先找首个严格大于 key 的零基位置 p。若 p 为 0 则不存在，否则一基答案恰为 p。
> 7.4 加一个环，应输出 Impossible。加一条 0 时长的边仍要统计入度。
> 9.5 两考点各一人同分，总名次与本地名次都为 1，按考号升序输出。

# 考前最后十分钟

| 剩余时间 | 闭卷说出答案 |
| --- | --- |
| 10–8 分钟 | 二分相等时移哪边？后缀式先弹谁？KMP 匹配成功后 j 退到哪里？ |
| 8–6 分钟 | 树根在哪里？空孩子用 0 还是 −1？要输出值还是编号？ |
| 6–4 分钟 | 图从 0 还是 1 编号？有向还是无向？只从一个源出发还是补扫全图？ |
| 4–2 分钟 | 连通总费用用 Kruskal，非负单源用 Dijkstra，全源用 Floyd，前置汇合用拓扑加 max。 |
| 2–0 分钟 | 读完多组输入，清空状态，核对溢出、精度、空格、大小写和行尾。先交已跑通的题。 |

**卡住时按症状排查**

- 编译失败，先读第一条错误，查头文件、分号、类型。运行崩溃，先查空栈、负下标、数组容量、递归出口。
- 样例过但答案错，先试大小为 1、全相等、末段最长、空结果、并列最优、断图和多组数据。超时再看是否重复搜索、大矩阵扫描或循环边界没有收缩。

**错题回炉**　只记能复现问题的最小输入。若看过答案，隔一段时间重新打开空文件，别在已写好的代码上修修补补。

| 题号 | 错在哪一行 | 最小失败输入 | 正确输出 | 隔天独写 |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

[[#两天安排|回到两天安排]] · [[数据结构实验题|按实验查完整代码]] · [[数据结构|回看主笔记]]
