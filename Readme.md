# 🎯 Data Structures and Algorithms Guide

> **Ngôn ngữ**: C/C++

---

## 📚 Những kỹ thuật quan trọng

### 1. 👉 Two Pointers (Hai con trỏ) (TC: O(n), SC: O(1))

**Khi nào dùng?** Khi cần tìm cặp phần tử trong mảng đã sắp xếp

**Cách hoạt động:**

```
Mảng: [1, 2, 3, 4, 5, 6]
       ↑              ↑
       left          right

- Nếu sum > target → right--
- Nếu sum < target → left++
- Nếu sum = target → Tìm thấy!
```

**🎯 Quy tắc vàng:**

- **Tổng lớn** → dịch `right` sang trái (giảm tổng)
- **Tổng nhỏ** → dịch `left` sang phải (tăng tổng)
- **Lý do:** Mảng tăng dần → `arr[right--]` nhỏ hơn, `arr[left++]` lớn hơn

**Template cơ bản:**

```cpp
int left = 0, right = n - 1;
while (left < right) {
    int sum = arr[left] + arr[right];
    if (sum == target) {
        // Tìm thấy!
        return {left, right};
    } else if (sum > target) {
        right--;  // Giảm tổng
    } else {
        left++;   // Tăng tổng
    }
}
```

**Ví dụ bài:** Two Sum II, 3Sum, Container With Most Water

---

### 2. 🪟 Sliding Window (Cửa sổ trượt) (TC: O(n), SC: O(1) hoặc O(k))

**Khi nào dùng?** Khi cần tìm đoạn con liên tiếp thỏa mãn điều kiện

**Cách hoạt động:**

```
Mảng: [1, 2, 3, 4, 5]
       [---]           ← Cửa sổ ban đầu
           [---]       ← Trượt sang phải
```

**🎯 Quy tắc vàng:**

- **Mở rộng:** `right++`, thêm `arr[right]` vào window
- **Thu nhỏ:** Nếu window không hợp lệ → `left++`, loại `arr[left]`
- **Lưu ý:** Chỉ chuẩn khi **không có số âm**

**Template cơ bản:**

```cpp
int left = 0;
for (int right = 0; right < n; right++) {
    // Thêm phần tử vào window
    windowSum += arr[right];

    while (windowSum > target) {  // Window không hợp lệ
        windowSum -= arr[left];   // Loại bỏ phần tử từ left
        left++;
    }

    // Cập nhật kết quả khi window hợp lệ
    maxLength = max(maxLength, right - left + 1);
}
```

**💡 Mẹo nhớ:**

- Muốn **tăng tổng** → `right++`
- **Tổng quá lớn** → `left++`

**Ví dụ bài:** Longest Substring Without Repeating Characters, Minimum Window Substring

---

### 3. 🗺️ HashMap & HashSet (TC: O(n), SC: O(n))

**🎯 Quy tắc chọn:**

- **HashSet** → Kiểm tra tồn tại/trùng lặp
- **HashMap** → Đếm tần suất, lưu index, prefix sum

**HashSet** = Kiểm tra có tồn tại không?

```cpp
unordered_set<int> seen;
if (seen.count(num)) {
    // Đã thấy rồi!
}
seen.insert(num);
```

**HashMap** = Lưu thông tin thêm (tần suất, vị trí...)

```cpp
unordered_map<int, int> freq;
freq[num]++;  // Đếm tần suất

// Hoặc lưu index cho Two Sum
unordered_map<int, int> indexMap;
indexMap[value] = index;
```

**💡 HashMap trong bài toán Substring:**

- Lưu tần suất ký tự trong đoạn
- **Minimum Window Substring:** So sánh `map_need` và `map_have`
- **Find All Anagrams:** Sliding window với độ dài = pattern
- **Substring with Concatenation:** `map[word] = count`, quét theo step = word_length

**Ví dụ bài:** Two Sum, Group Anagrams, Top K Frequent Elements

---

### 4. 🔍 Binary Search (Tìm kiếm nhị phân) (TC: O(log n), SC: O(1))

**Khi nào dùng?** Mảng đã sắp xếp + tìm kiếm nhanh

**🎯 Quy tắc vàng:**

- `nums[mid] < target` → tìm bên phải → `left = mid + 1`
- `nums[mid] > target` → tìm bên trái → `right = mid - 1`

**Template chuẩn:**

```cpp
int left = 0, right = n - 1;
while (left <= right) {
    int mid = left + (right - left) / 2;

    if (nums[mid] == target) return mid;
    else if (nums[mid] < target) left = mid + 1;
    else right = mid - 1;
}
return -1;  // Không tìm thấy
```

**💡 Lower Bound / Upper Bound:**

- **Lower Bound:** Tìm vị trí ≥ target nhỏ nhất → kết quả: `left`
- **Upper Bound:** Tìm vị trí > target nhỏ nhất → kết quả: `left`

**🔥 Binary Search trên ma trận 2D:**

- Ma trận `n x m` coi như mảng 1D kích thước `n*m`
- Chuyển đổi: `row = idx / m`, `col = idx % m`

**🍌 Binary Search on Answer (Tìm đáp án):**
_Insight từ bài Koko Eating Bananas_

**Khi nào dùng?** Thay vì brute force từ 1 → max, dùng binary search để tìm đáp án

**Ý tưởng:**

- Thay vì lặp `for (int speed = 1; speed <= maxPiles; speed++)`
- Dùng binary search: `left = 1, right = maxPiles`
- Kiểm tra `canFinish(mid)` → thu hẹp không gian tìm kiếm

**Template:**

```cpp
int left = 1, right = maxValue;
while (left < right) {
    int mid = left + (right - left) / 2;

    if (canSolve(mid)) {
        right = mid;  // Có thể giải được, thử nhỏ hơn
    } else {
        left = mid + 1;  // Không giải được, cần lớn hơn
    }
}
return left;  // Đáp án nhỏ nhất
```

**💡 Nhận biết Binary Search on Answer:**

- Câu hỏi dạng: "Tìm giá trị **nhỏ nhất/lớn nhất** thỏa mãn điều kiện"
- Có thể kiểm tra một giá trị có hợp lệ không trong O(n)
- Không gian tìm kiếm có tính monotonic (tăng/giảm dần)

**Ví dụ bài:** Binary Search, Koko Eating Bananas, Search in Rotated Sorted Array

---

### 5. 📚 Stack (Ngăn xếp) (TC: O(n), SC: O(n))

**Nguyên tắc:** Vào sau - Ra trước (LIFO)

**Khi nào dùng?**

- ✅ Kiểm tra dấu ngoặc hợp lệ
- ✅ Tính toán biểu thức
- ✅ Tìm phần tử lớn/nhỏ tiếp theo

**🎯 Lời khuyên quan trọng:**

1. **Xác định rõ stack dùng để làm gì:** giữ giá trị, index, hay trạng thái
2. **Luôn suy nghĩ về điều kiện pop** – chìa khóa của stack
3. **Chú ý stack rỗng** trước khi truy cập `top()`
4. **Dùng index thay vì value** khi cần tính khoảng cách

**Ví dụ đơn giản - Valid Parentheses:**

```cpp
stack<char> st;
for (char c : s) {
    if (c == '(') st.push(')');
    else if (c == '{') st.push('}');
    else if (c == '[') st.push(']');
    else {
        if (st.empty() || st.top() != c) return false;
        st.pop();
    }
}
return st.empty();
```

**💡 Monotonic Stack (Stack đơn điệu):**

- **Stack tăng dần** → tìm phần tử nhỏ hơn tiếp theo
- **Stack giảm dần** → tìm phần tử lớn hơn tiếp theo
- **Độ phức tạp:** Mỗi phần tử push & pop đúng 1 lần → O(n)
- **Ứng dụng:** Largest Rectangle, Trapping Rain Water, Daily Temperatures

**Ví dụ bài:** Valid Parentheses, Daily Temperatures, Largest Rectangle in Histogram

---

### 6. 🔗 Linked List (Danh sách liên kết) (TC: O(n), SC: O(1))

**Nguyên tắc:** Mỗi node chứa data + pointer đến node tiếp theo

**🎯 Dummy Node - Kỹ thuật vàng:**

**Khi nào dùng?** Khi cần xây dựng linked list mới mà không biết trước head

**Tại sao cần Dummy?**

- ✅ Không cần khởi tạo head trước
- ✅ Xử lý edge case dễ dàng (list rỗng, xóa head...)
- ✅ Code đơn giản, ít bug hơn

**Template cơ bản:**

```cpp
ListNode* dummy = new ListNode(0);  // Dummy node
ListNode* current = dummy;

// Xây dựng list
while (condition) {
    current->next = new ListNode(value);
    current = current->next;
}

return dummy->next;  // Trả về head thật
```

**💡 Ví dụ thực tế - Merge Two Sorted Lists:**

```cpp
ListNode* mergeTwoLists(ListNode* l1, ListNode* l2) {
    ListNode* dummy = new ListNode(0);
    ListNode* current = dummy;

    while (l1 && l2) {
        if (l1->val <= l2->val) {
            current->next = l1;
            l1 = l1->next;
        } else {
            current->next = l2;
            l2 = l2->next;
        }
        current = current->next;
    }

    current->next = l1 ? l1 : l2;  // Nối phần còn lại
    return dummy->next;  // Dummy đánh dấu đầu list
}
```

**🔥 Lợi ích của Dummy Node:**

1. **Không cần check head = NULL** → code sạch hơn
2. **Xử lý uniformly** → không cần case đặc biệt cho node đầu
3. **Dễ debug** → luôn có điểm bắt đầu cố định

---

**🐢🐰 Slow-Fast Pointers (Floyd's Algorithm):**

**Khi nào dùng?** Tìm middle node, detect cycle, tìm node thứ k từ cuối

**Nguyên lý:**

- **Slow pointer:** di chuyển 1 bước/lần
- **Fast pointer:** di chuyển 2 bước/lần
- Khi fast đến cuối → slow ở giữa list!

**🎯 Tìm middle node:**

```cpp
ListNode* findMiddle(ListNode* head) {
    ListNode* slow = head;
    ListNode* fast = head;

    while (fast && fast->next) {
        slow = slow->next;        // 1 bước
        fast = fast->next->next;  // 2 bước
    }

    return slow;  // Middle node
}
```

**💡 Tại sao hoạt động?**

```
List: 1 → 2 → 3 → 4 → 5
      s   f              (bước 1)
          s       f      (bước 2)
              s     f    (bước 3: fast->next = NULL, dừng)
```

**🔥 Các ứng dụng khác:**

**1. Detect Cycle:**

```cpp
bool hasCycle(ListNode* head) {
    ListNode* slow = head;
    ListNode* fast = head;

    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;

        if (slow == fast) return true;  // Gặp nhau = có cycle
    }

    return false;
}
```

**2. Find Kth from End:**

```cpp
ListNode* findKthFromEnd(ListNode* head, int k) {
    ListNode* slow = head;
    ListNode* fast = head;

    // Fast đi trước k bước
    for (int i = 0; i < k; i++) {
        fast = fast->next;
    }

    // Cùng di chuyển đến khi fast = NULL
    while (fast) {
        slow = slow->next;
        fast = fast->next;
    }

    return slow;  // Kth from end
}
```

**� Advanced: Remove Nth Node from End (LeetCode 19)**
_Kết hợp Dummy Node + Slow-Fast Pointers_

**Insight quan trọng:** Fast chạy trước **n+1 bước** → slow dừng ngay **trước node cần xóa**

```cpp
ListNode* removeNthFromEnd(ListNode* head, int n) {
    ListNode* dummy = new ListNode(0);  // Dummy để handle edge case
    dummy->next = head;

    ListNode* slow = dummy;  // Bắt đầu từ dummy
    ListNode* fast = dummy;  // Bắt đầu từ dummy

    // Fast đi trước n+1 bước (quan trọng: +1!)
    for (int i = 0; i <= n; i++) {
        fast = fast->next;
    }

    // Cùng di chuyển đến khi fast = NULL
    while (fast) {
        slow = slow->next;
        fast = fast->next;
    }

    // Bây giờ slow ở ngay TRƯỚC node cần xóa
    slow->next = slow->next->next;  // Xóa node

    return dummy->next;  // Trả về head mới
}
```

**💡 Tại sao n+1 bước?**

```
List: 1 → 2 → 3 → 4 → 5, remove 2nd from end (node 4)
      d   s   f              (fast đi trước 3 bước = n+1)
          d   s       f      (cùng di chuyển)
              d   s     f    (cùng di chuyển)
                  d   s  f   (fast = NULL, dừng)

Kết quả: slow ở node 3, slow->next là node 4 (cần xóa)
```

**🎯 Lợi ích của kỹ thuật này:**

1. **O(n) time, O(1) space** - chỉ 1 lần duyệt
2. **Handle edge cases** - dummy giải quyết trường hợp xóa head
3. **Elegant solution** - không cần đếm length trước

**🔥 Edge cases được xử lý:**

- **List có 1 node:** dummy->next = NULL
- **Xóa head node:** dummy giúp return đúng head mới
- **n = length:** xóa node đầu tiên

**�💡 Mẹo nhớ:**

- **Tìm middle** → fast đi 2, slow đi 1
- **Detect cycle** → nếu gặp nhau = có cycle
- **Kth from end** → fast đi trước k bước

**Ví dụ bài về Slow-Fast:** Middle of Linked List, Linked List Cycle, Remove Nth Node from End

---

**🗺️ HashMap Deep Copy - Copy List with Random Pointer**
_Kỹ thuật phức tạp nhưng rất quan trọng_

**Problem:** Copy linked list có thêm random pointer (LeetCode 138)

**Tại sao khó?** Vì random pointer có thể trỏ đến node chưa được tạo!

**💡 Ý tưởng:** Dùng HashMap để map old_node → new_node

**🎯 Approach đơn giản - 2 Pass:**

```cpp
Node* copyRandomList(Node* head) {
    if (!head) return nullptr;

    unordered_map<Node*, Node*> oldToNew;

    // Pass 1: Tạo tất cả new nodes, chỉ copy value
    Node* curr = head;
    while (curr) {
        oldToNew[curr] = new Node(curr->val);
        curr = curr->next;
    }

    // Pass 2: Nối next và random pointers
    curr = head;
    while (curr) {
        Node* newNode = oldToNew[curr];

        // Nối next pointer
        if (curr->next) {
            newNode->next = oldToNew[curr->next];
        }

        // Nối random pointer
        if (curr->random) {
            newNode->random = oldToNew[curr->random];
        }

        curr = curr->next;
    }

    return oldToNew[head];
}
```

**💭 Giải thích từng bước:**

**Bước 1 - Tạo mapping:**

```
Original: A → B → C
          ↓random to C

Map: {A: A', B: B', C: C'}  // A' là copy của A
```

**Bước 2 - Nối pointers:**

```
Với A: A' next = map[A.next] = map[B] = B'
       A' random = map[A.random] = map[C] = C'
```

**🔥 Approach nâng cao - 1 Pass với lazy creation:**

```cpp
Node* copyRandomList(Node* head) {
    unordered_map<Node*, Node*> oldToNew;

    function<Node*(Node*)> getClone = [&](Node* node) -> Node* {
        if (!node) return nullptr;

        if (oldToNew.find(node) != oldToNew.end()) {
            return oldToNew[node];  // Đã tạo rồi
        }

        // Tạo mới và recursive
        oldToNew[node] = new Node(node->val);
        oldToNew[node]->next = getClone(node->next);
        oldToNew[node]->random = getClone(node->random);

        return oldToNew[node];
    };

    return getClone(head);
}
```

**💡 Tips để không bị confuse:**

1. **HashMap lưu gì?** `old_node → new_node`
2. **Tại sao cần HashMap?** Vì random có thể trỏ tới node chưa tạo
3. **Khi nào dùng?** Khi cần copy structure phức tạp có multiple pointers
4. **Pattern:** Create nodes trước → Link pointers sau

**🎯 Ví dụ trace:**

```
Original: 1 → 2 → 3
          ↑random   ↑random
          to 3      to 1

Step 1: Map {1:1', 2:2', 3:3'}
Step 2: 1'.next = 2', 1'.random = 3'
        2'.next = 3', 2'.random = 1'
        3'.next = null, 3'.random = null
```

**Ví dụ bài:** Merge Two Sorted Lists, Add Two Numbers, Remove Duplicates, Copy List with Random Pointer

---

### 7. 🔄 Backtracking (Quay lui) (TC: O(2^n) hoặc O(n!), SC: O(n))

**Khi nào dùng?** Khi cần thử tất cả khả năng, sinh tổ hợp, hoán vị, giải bài toán tìm tất cả đáp án.

**Nguyên lý:**

- Thử từng lựa chọn một, nếu không hợp lệ thì quay lui (backtrack).
- Thường dùng đệ quy, mỗi bước thử một lựa chọn, rồi quay lại trạng thái trước đó.

**Template cơ bản:**

```cpp
void backtrack(vector<int>& path) {
    if (đủ điều kiện dừng) {
        // Lưu kết quả
        return;
    }
    for (int lựa chọn : các lựa chọn) {
        if (không hợp lệ) continue;
        // Chọn
        path.push_back(lựa chọn);
        backtrack(path);
        // Bỏ chọn (quay lui)
        path.pop_back();
    }
}
```

**Ví dụ điển hình:**

- **Sinh tất cả hoán vị:**

```cpp
void permute(vector<int>& nums, vector<int>& path, vector<bool>& used, vector<vector<int>>& res) {
    if (path.size() == nums.size()) {
        res.push_back(path);
        return;
    }
    for (int i = 0; i < nums.size(); i++) {
        if (used[i]) continue;
        used[i] = true;
        path.push_back(nums[i]);
        permute(nums, path, used, res);
        path.pop_back();
        used[i] = false;
    }
}
```

- **N-Queens, Sudoku, Subsets, Combination Sum, Word Search...**

**🔑 Nguyên tắc Backtracking + for:**

- Vòng for = nhiều nhánh thử. Mỗi giá trị của j trong for là một “nhánh” khác nhau.
- Pattern thường gặp:

```cpp
for (int j = i; j < n; j++) {
    // chọn 1 đoạn từ i..j
    // thử đi tiếp
}
```

- Biến cục bộ trong dfs không reset sau mỗi vòng for, chỉ reset khi gọi dfs mới (stack frame mới).
- Trong cùng một vòng for, biến được cộng dồn → dùng cho các substring kiểu "a", "aa", "aaa".
- Backtracking = push rồi pop:

```cpp
sol.push_back(x);   // chọn
dfs(...);           // thử
sol.pop_back();     // bỏ chọn (reset trạng thái)
```

- Quên pop_back là sai liền!
- Luôn cần điều kiện dừng rõ ràng (base case): thường là “đi hết mảng/chuỗi” → lưu kết quả.
- Hai cách build substring:
  - Dùng substr(i, j-i+1): gọn, dễ hiểu, nhưng copy chuỗi nhiều.
  - Dùng curr.push_back(s[j]): tiết kiệm copy, nhưng phải để ý vòng for.

**💡 Mẹo luyện tập:**

- Viết cây đệ quy ra giấy để hình dung các nhánh.
- Khi debug, in trạng thái của sol tại mỗi bước để hiểu code chạy thế nào.

```cpp
for (int j = i; j < s.size(); j++) {
    curr += s[j];
    cout << "i=" << i << " j=" << j << " curr=" << curr << endl;
    ...
}
```

**Pattern chung:**

- Subset / Combination: for từ i đến n-1.
- Permutation: for từ 0 đến n-1, dùng visited array.
- Partition: for từ i đến n-1, kiểm tra hợp lệ rồi chia tiếp.

**📌 Tóm lại:**

- for → thử nhiều nhánh
- push → dfs → pop
- base case = khi đủ điều kiện → lưu kết quả

---

**🧭 Backtracking trên ma trận - đi 4 hướng (Rat in a Maze) (TC: O(4^n), SC: O(n\*m))**

- Dùng mảng dx, dy để đại diện cho 4 hướng: lên, xuống, trái, phải.
- Luôn kiểm tra điều kiện hợp lệ trước khi đi tiếp (không ra ngoài, không đi vào ô cấm, không đi lại ô đã thăm).
- Đánh dấu visited trước khi đi tiếp, và bỏ đánh dấu (backtrack) sau khi quay lui.

**Template code:**

```cpp
int dx[4] = {0, 0, 1, -1}; // phải, trái, xuống, lên
int dy[4] = {1, -1, 0, 0};
string dir = "RLUD";

void dfs(int x, int y) {
    if (đến đích) {
        // Lưu kết quả
        return;
    }
    for (int dir = 0; dir < 4; dir++) {
        int nx = x + dx[dir];
        int ny = y + dy[dir];
        if (nx < 0 || ny < 0 || nx >= n || ny >= m) continue; // ra ngoài
        if (maze[nx][ny] == 0 || visited[nx][ny]) continue;   // ô cấm hoặc đã thăm
        visited[nx][ny] = true;
        dfs(nx, ny);
        visited[nx][ny] = false; // backtrack
    }
}
```

**Mẹo thực chiến:**

- Luôn dùng visited để tránh đi vòng lặp vô hạn.
- Có thể lưu đường đi bằng một vector<pair<int,int>> hoặc string.
- Nếu cần tìm tất cả đường đi, mỗi lần đến đích thì lưu lại đường đi hiện tại.
- Có thể dùng thêm mảng ký tự để lưu hướng đi (U, D, L, R).

**Ví dụ bài:** Rat in a Maze, Word Search, Unique Paths III, Flood Fill

---

**🍊 BFS dùng 2 queue để tính thời gian lan truyền (Rotting Fruit/Oranges) (TC: O(n*m), SC: O(n*m))**

- Dùng BFS để lan truyền trạng thái qua từng "level" (từng phút/từng bước).
- Sử dụng 2 queue (hoặc 1 queue + biến đếm level) để tách rõ từng lượt lan truyền.
- Mỗi lần duyệt hết một queue, tăng thời gian lên 1 đơn vị.

**Template code:**

```cpp
queue<pair<int,int>> q, next;
int minutes = 0;
q.push({x, y}); // các vị trí ban đầu
while (!q.empty()) {
    while (!q.empty()) {
        auto [i, j] = q.front(); q.pop();
        for (int d = 0; d < 4; d++) {
            int ni = i + dx[d], nj = j + dy[d];
            if (ni < 0 || nj < 0 || ni >= n || nj >= m) continue;
            if (grid[ni][nj] == 1) {
                grid[ni][nj] = 2; // chuyển thành rotten
                next.push({ni, nj});
            }
        }
    }
    if (!next.empty()) minutes++;
    swap(q, next); // sang lượt tiếp theo
}
```

**🌳 Level-order BFS dùng 1 queue + biến size (TC: O(n*m), SC: O(n*m))**

- Dùng 1 queue, mỗi lần duyệt đúng size phần tử là xong 1 level (1 lượt lan truyền/thời gian).
- Sau mỗi vòng for size, tăng biến đếm level/time lên 1.

**Template code:**

```cpp
queue<pair<int,int>> q;
int minutes = 0;
q.push({x, y}); // các vị trí ban đầu
while (!q.empty()) {
    int sz = q.size();
    for (int i = 0; i < sz; i++) {
        auto [r, c] = q.front(); q.pop();
        for (int d = 0; d < 4; d++) {
            int nr = r + dx[d], nc = c + dy[d];
            if (nr < 0 || nc < 0 || nr >= n || nc >= m) continue;
            if (grid[nr][nc] == 1) {
                grid[nr][nc] = 2;
                q.push({nr, nc});
            }
        }
    }
    if (!q.empty()) minutes++;
}
```

**Mẹo thực chiến:**

- Dùng size để tách rõ từng lượt/level, không cần 2 queue.
- Rất hữu ích cho các bài BFS trên lưới, cây, hoặc lan truyền trạng thái.
- Có thể áp dụng cho các bài tìm đường đi ngắn nhất, tính thời gian, v.v.

**Ví dụ bài:** Rotting Oranges, Binary Tree Level Order Traversal, Zombie in Matrix

---

**🌊 Boundary Traversal / Edge-based DFS/BFS (Flood Fill từ biên):**

- Chiến lược: Đánh dấu tất cả các ô kết nối với biên trước, sau đó xử lý phần còn lại.
- Ý tưởng: Chỉ duyệt những ô “có khả năng thoát ra biên”, đánh dấu tạm thời. Các ô chưa đánh dấu → chắc chắn bị bao vây → xử lý theo yêu cầu.
- Thường dùng cho các bài grid 2D có vùng bị bao vây hoặc cần xác định vùng an toàn.

**Các bài áp dụng:**

- Surrounded Regions (LeetCode 130): Đánh dấu vùng nối biên, đổi phần còn lại thành 'X'.
- Number of Enclaves / Closed Islands (LeetCode 1020): Đếm số ô đất không thể đi ra biên.
- Pacific Atlantic Water Flow: Đánh dấu vùng nước có thể chảy ra cả hai đại dương từ biên.
- Các bài Islands / Flood Fill biến thể, Path/Escape Problems.

**Lợi ích:**

- Giảm số lượng DFS/BFS, không cần duyệt toàn bộ board cho mỗi ô.
- Dễ lập trình, ít lỗi hơn so với kiểm tra từng vùng nhỏ.
- Chuẩn cho bài toán “vùng bị bao vây / vùng không kết nối với biên”.

**Template code:**

```cpp
// Đánh dấu từ biên
for (int i = 0; i < n; i++) dfs(i, 0), dfs(i, m-1);
for (int j = 0; j < m; j++) dfs(0, j), dfs(n-1, j);
// Sau đó xử lý các ô chưa đánh dấu
for (int i = 0; i < n; i++)
    for (int j = 0; j < m; j++)
        if (!visited[i][j]) ... // xử lý theo đề bài
```

---

## 🎯 Bài học quan trọng

### ⚡ Khi nào dùng kỹ thuật nào?

| Tình huống                         | Kỹ thuật           |
| ---------------------------------- | ------------------ |
| Tìm cặp số có tổng = target        | Two Pointers       |
| Tìm đoạn con dài nhất/ngắn nhất    | Sliding Window     |
| Kiểm tra có tồn tại không?         | HashSet            |
| Đếm tần suất, lưu vị trí           | HashMap            |
| Tìm kiếm trong mảng đã sort        | Binary Search      |
| Xây dựng linked list mới           | Dummy Node         |
| Tìm middle/cycle trong linked list | Slow-Fast Pointers |
| Copy linked list phức tạp          | HashMap Deep Copy  |
| Sinh tổ hợp/hoán vị/tất cả đáp án  | Backtracking       |
| Kiểm tra cấu trúc hợp lệ           | Stack              |

### 🔥 Tips quan trọng

1. **Đọc kỹ đề bài** - Mảng có được sort chưa? Có số âm không?
2. **Vẽ ví dụ nhỏ** - Test tay trước khi code
3. **Edge cases** - Mảng rỗng, một phần tử, tất cả giống nhau
4. **Time complexity** - Thường O(n) hoặc O(n log n) là đủ tốt

### 📈 Roadmap tiếp theo

**Đã thành thạo:** Arrays, Strings, Hash, Binary Search, Stack, Linked List, Backtracking  
**Cần học thêm:** Dynamic Programming, Trees, Graphs

---

## 📊 Bảng tổng hợp các kỹ thuật

| Kỹ thuật                    | Khi nào dùng                   | TC           | SC        |
| --------------------------- | ------------------------------ | ------------ | --------- |
| Two Pointers                | Tìm cặp, đoạn liên tiếp        | O(n)         | O(1)      |
| Sliding Window              | Đoạn con liên tiếp             | O(n)         | O(1)/O(k) |
| HashMap/HashSet             | Tần suất, kiểm tra tồn tại     | O(n)         | O(n)      |
| Binary Search               | Mảng đã sort, tìm kiếm nhanh   | O(log n)     | O(1)      |
| Stack                       | Kiểm tra cấu trúc, monotonic   | O(n)         | O(n)      |
| Linked List                 | Xây dựng, duyệt list           | O(n)         | O(1)      |
| Backtracking                | Sinh tổ hợp, hoán vị, chia     | O(2^n)/O(n!) | O(n)      |
| Backtracking trên grid/maze | Tìm đường đi, tổ hợp trên lưới | O(4^n)       | O(n\*m)   |
| BFS 2 queue/size-based      | Lan truyền, level-order        | O(n\*m)      | O(n\*m)   |
| HashMap Deep Copy           | Copy list/graph phức tạp       | O(n)         | O(n)      |

---

**💡 Trade-offs nổi bật:**

- BFS 2 queue vs BFS size-based: cùng TC/SC, nhưng size-based code gọn hơn, dễ đọc hơn.
- HashMap vs Sorting (Top K Frequent):
  - HashMap: TC O(n), SC O(n)
  - Sorting: TC O(n log n), SC O(1) nếu sort in-place
  - **Tình huống thực tế:** Nếu input rất lớn (10^7), dùng HashMap sẽ tốn bộ nhớ quá nhiều → ưu tiên sorting in-place để tiết kiệm SC.
- Đệ quy vs Iterative (DFS/BFS):
  - Đệ quy (recursive): code ngắn, dễ viết, nhưng dễ stack overflow khi grid lớn hoặc depth lớn.
  - Iterative (dùng stack/queue): an toàn hơn, không lo tràn stack, phù hợp cho input lớn.
- Clarity vs Performance:
  - Đôi khi một giải pháp O(n log n) nhưng code dễ hiểu hơn O(n) → vẫn nên dùng trong phỏng vấn nếu giải thích rõ lý do chọn.
  - Ưu tiên clarity khi thời gian chênh lệch không quá lớn, nhất là khi cần teamwork hoặc bảo trì code.

**Tóm lại:**

- Luôn cân nhắc trade-off giữa tốc độ, bộ nhớ, độ rõ ràng và độ an toàn của code.
- Chọn giải pháp phù hợp với bài toán, input thực tế, và yêu cầu phỏng vấn.

---

## 👨‍💻 Author

> **Người biên soạn:** Nguyễn Ngọc Bình  
> **Email:** binhnguyenngoc.it@gmail.com  
> **GitHub:** [@ngocbinh15](https://github.com/ngocbinh15)  
> **Cập nhật lần cuối:** 09/2025

_Keep coding, keep learning! 🚀_
