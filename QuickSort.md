首先，快速排序法會從所有資料中選擇一個支點(pivot)(程式中選擇最右邊)，支點的挑選往往決定了快速排序法的執行效率。然後，假設我們需要將資料由小排到大，我們需要把所有小於支點的資料移動到支點之前、並把所有大於支點的資料移動到支點之後。
由途中可清楚看到透過recursive的方式，達到整體的flow:

![](https://i2.wp.com/www.techiedelight.com/wp-content/uploads/Quicksort.png?w=1100&ssl=1)

時間複雜度(Time Complexity)

Best Case：Ο(n log n)

Worst Case：Ο(n^2)　

Average Case：Ο(n log n)