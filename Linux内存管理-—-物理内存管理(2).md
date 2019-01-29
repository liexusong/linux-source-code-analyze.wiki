### 伙伴系统分配算法
在上一节, 我们介绍了Linux内核怎么管理系统中的物理内存. 但有时候内核需要分配一些物理内存地址也连续的内存页, 所以Linux使用了 `伙伴系统分配算法` 来管理系统中的物理内存页.

上一节说过, 内核使用 `alloc_pages()` 函数来分配内存页, 而 `alloc_pages()` 函数最后会调用 `rmqueue()` 函数来分配内存页, `rmqueue()` 函数原型如下:
```cpp
static struct page * rmqueue(zone_t *zone, unsigned long order);
```
参数 `zone` 是内存管理区, 而 `order` 是要分配 2<sup>order</sup> 个内存页. 由于 `rmqueue()` 函数使用了伙伴系统算法, 所以下面先来介绍一下伙伴系统算法的原理.

伙伴系统算法的核心是 `伙伴`, 那什么是伙伴呢? 在Linux内核中, 把两个物理地址相邻的内存页当作成伙伴, 