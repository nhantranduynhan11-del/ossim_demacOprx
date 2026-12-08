# Kịch Bản Thuyết Trình Theo Từng Slide (`SLIDE_OS_ASSIGNMENT`)

> **Thứ tự trình bày trên bộ slide hiện tại:** **Khôi (Slide 2–3)** → **Nhân (Slide 4–5)** → **Linh (Slide 6)** → **Thành (Slide 7–9)** → **Hỏi đáp / Demo (Slide 10)**.
> Mỗi bạn nói khoảng **2 phút**, không đọc lại chữ trên slide mà giải thích theo mạch **"vấn đề → cách nhóm giải quyết → minh chứng test/code"**.

---

## Slide 1 — Trang Bìa
* **Người nói:** **Khôi** *(hoặc Thành — 15 giây mở đầu)*
* **Kịch bản nói:**
  > *"Em chào thầy, nhóm 08 lớp L01 xin phép trình bày bài tập lớn môn Hệ điều hành: Mô phỏng hệ điều hành `ossim_demacOprx`. Nhóm gồm 4 thành viên theo bảng phân công trên màn hình. Mỗi thành viên sẽ trình bày phần hiện thực trọng tâm của mình trong khoảng 2 phút, sau đó nhóm xin chạy demo thực tế và trả lời câu hỏi của thầy."*

---

## Slide 2 — Scheduler MLQ *(Khôi — ~1 phút)*
* **Kịch bản nói:**
  > *"Về phần lập lịch, nhóm hiện thực bộ lập lịch MLQ gồm 140 hàng đợi ưu tiên với hạn ngạch `slot[p] = 140 - p`. Trên hình Gantt của test `./os sched` với 2 CPU và quantum = 4, thầy có thể thấy CPU 0 và CPU 1 cùng lấy các tiến trình từ `mlq_ready_queue` và chạy luân phiên đúng theo độ ưu tiên.*
  > *Điểm đáng chú ý trong hiện thực của nhóm: hàm `get_mlq_proc()` giữ trạng thái `current_prio` giữa các lần gọi (hết `slot` hoặc hết queue mới chuyển mức tiếp theo), dùng `queue_lock` để bảo vệ cả `mlq_ready_queue` lẫn `running_list`, và bổ sung hàm `find_running_proc_by_pid()` để lớp kernel tra cứu lại PCB hợp lệ từ PID thay vì nhận trực tiếp con trỏ từ user."*
* **Các hàm & file cần học kỹ để trả lời thầy:**
  * [src/sched.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/sched.c): `init_scheduler()`, `get_mlq_proc()` (logic `current_prio` + 2 vòng quét `pass`), `put_mlq_proc()`, `add_mlq_proc()`, `finish_proc()`, `find_running_proc_by_pid()`.
  * [src/queue.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/queue.c): `enqueue()`, `dequeue()`, `purgequeue()`.
  * **Câu hỏi thầy hay hỏi:** *"Trong `sched_1`, tại sao tiến trình ưu tiên cao hơn (`prio=0`) vào sau nhưng tiến trình `prio=4` vẫn chạy tiếp?"* → Trả lời: do `get_mlq_proc()` dùng thiết kế *stateful* nhớ `current_prio` (giải thích đúng đặc điểm trong khung đề).

---

## Slide 3 — Co-processor: DMA bất đồng bộ và ngắt `SIGUSR1` *(Khôi — ~1 phút)*
* **Kịch bản nói:**
  > *"Về phần Co-processor, thay vì dùng hàm `memcpy` giả lập ở phụ lục, nhóm tích hợp chip DMA RTL chạy thật trên **Verilator** ở một luồng `co_processor()` riêng.*
  > *Như sơ đồ timeline của test `khoi_dma_nonblocking_test`: tại slot 5, PID 1 gửi yêu cầu truyền 512 B rồi kết thúc; CPU 0 không bị chặn đứng mà lập tức chuyển sang chạy xong PID 2 từ slot 6 đến 12. Vì DMA vẫn đang chạy trên bộ nhớ của PID 1, PCB của PID 1 được giữ lại trong `deferred_pcb_list`. Đến slot 18, chip RTL truyền xong, worker đẩy kết quả vào hàng đợi IRQ và bắn tín hiệu `SIGUSR1` về CPU. Signal handler chỉ bật cờ `sig_atomic_t cpu_irq_pending` cho an toàn, rồi ở đầu nhịp kế tiếp `dma_handle_pending_irqs()` mới tháo pin frame và giải phóng PCB của PID 1."*
* **Các hàm & file cần học kỹ để trả lời thầy:**
  * [src/os.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/os.c): `co_processor()`, `dma_signal_handler()`, `dma_notify_cpu()`, `dma_handle_pending_irqs()`, `dma_completion_handler()`, `reap_deferred_pcbs()`, `cpu_routine()` (đoạn `deferred_pcb`).
  * [src/dpi_rtl.cpp](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/dpi_rtl.cpp): `dpi_rtl_dma_copy()` (đập xung `top->clk`, kiểm tra `ch_done`, `irq_seen`, `ch_error`).
  * [src/sysbus.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/sysbus.c): `dpi_bank_read32_legacy()`, `dpi_bank_write32_legacy()`, `dma_done_callback()`.
  * **Câu hỏi thầy hay hỏi:** *"Tại sao `dma_signal_handler` không gọi thẳng `free` hay `pthread_mutex_lock`?"* → Trả lời: tránh self-deadlock và vi phạm async-signal-safe khi `SIGUSR1` ngắt bất đồng bộ luồng CPU.

---

## Slide 4 — Layout bộ nhớ kiểu macOS *(Nhân — ~1 phút)*
* **Kịch bản nói:**
  > *"Ở phần bố cục bộ nhớ ảo, bản Linux cũ chỉ có một vùng heap phẳng từ địa chỉ `0x0`, nên lỗi truy cập con trỏ `NULL` không bị phát hiện và khối nhỏ/lớn trộn lẫn nhau.*
  > *Nhóm thiết kế lại theo mô hình macOS: đặt vùng cấm `__PAGEZERO` ở 4 KB đầu tiên để bắt mọi truy cập vào vùng `0x0..0xFFF`, chia heap user thành 3 vùng riêng biệt theo kích thước là `SMALL` ($\le 512$ B, căn 16 B), `MEDIUM` ($\le 4096$ B, căn 256 B) và `LARGE` ($> 4096$ B, căn 4 KB), còn nửa trên từ `0xFF00...` là vùng kernel dùng chung. Thiết kế này vừa giảm phân mảnh ngoài, vừa đảm bảo mọi địa chỉ đều căn $\ge 16$ B nên luôn thỏa điều kiện căn 4 byte của DMA, và cả 3 vùng nằm gọn trong 16 MB đầu nên chỉ tốn 6 bảng trang (24 KB). Kết quả test `./mm64test` đạt 82/82 PASS."*
* **Các hàm & file cần học kỹ để trả lời thầy:**
  * [include/mm64.h](file:///d:/HK261/OS/hk261_ossim_demacOprx/include/mm64.h): các macro `PAGING64_PAGEZERO_*`, `PAGING64_SMALL/MEDIUM/LARGE_*`, `PAGING64_IS_CANONICAL`, `PAGING64_IS_KERNEL_ADDR`, `PAGING64_IS_PAGEZERO_ADDR`.
  * [src/mm64.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/mm64.c): `init_mm()`, `mm64_new_vma()`, `mm64_vmaid_for_size()`, `mm64_align_size()`, `print_mm_layout()`.

---

## Slide 5 — Phân trang 5 cấp: số liệu đo được *(Nhân — ~1 phút)*
* **Kịch bản nói:**
  > *"Về phân trang 5 cấp 57-bit (`PGD → P4D → PUD → PMD → PT`), nếu cấp phẳng toàn bộ thì cần tới 256 TiB; nhờ cơ chế cấp bảng trang theo nhu cầu trong `pgtbl_walk()`, mỗi tiến trình thực tế chỉ tốn 4 KB (chỉ `calc`) đến 20–24 KB.*
  > *Để giảm chi phí 5 lần đọc bảng cho mỗi lần dịch địa chỉ, nhóm cài thêm **Page-walk cache 1 entry** giữ lại bảng `PT` của vùng 2 MiB vừa duyệt. Số liệu đo thực tế cho thấy trung bình số lần đọc bảng giảm từ `5.00` xuống còn `1.14 – 2.00` lần/dịch (ví dụ `kernel_copy` từ 145 xuống 33 lần đọc). Ngoài ra, với bộ nhớ kernel `kmalloc`, nhóm cài `alloc_contig_pages_range()` để cấp các frame vật lý liên tục đúng yêu cầu đề và `mm64_zero_frame()` để xóa trắng frame trước khi cấp cho chủ mới."*
* **Các hàm & file cần học kỹ để trả lời thầy:**
  * [src/mm64.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/mm64.c): `get_pd_from_address()`, `pgtbl_root()`, `pgtbl_walk()` (logic `pwc_valid` / `pwc_tag`), `pgtbl_find_pte()`, `alloc_contig_pages_range()`, `mm64_zero_frame()`, `print_pgtbl_stat()`.
  * **Câu hỏi thầy hay hỏi:** *"Làm sao biết `kmalloc` cấp khung vật lý liên tục và không rò dữ liệu cũ?"* → Mở `alloc_contig_pages_range()` (dùng bitmap tìm dãy frame trống liên tiếp) và `mm64_zero_frame()` + test T20, T21 trong `test/mm64_test.c`.

---

## Slide 6 — Cấp phát bộ nhớ ảo theo kích thước *(Linh — ~2 phút)*
* **Kịch bản nói:**
  > *"Khi tiến trình gọi `liballoc(size)`, thay vì ghi cứng vào `vma0` như bản khung ban đầu, hàm sẽ gọi `mm64_vmaid_for_size()` và `mm64_align_size()` để chọn đúng VMA và làm tròn kích thước theo quantum của vùng đó. Trong `__alloc()`, hệ thống tìm đoạn trống phù hợp trong `vm_freerg_list` của đúng `vmaid`; nếu chưa có mới gọi `SYSCALL 17` (`inc_vma_limit()`) để nới `sbrk` theo trang 4 KB và trả phần dư về lại danh sách trống.*
  > *Ở chiều ngược lại, các hàm `libfree`, `libread`, `libwrite` đều tra động `rgnode->vmaid` từ `symrgtbl`. Một cải tiến quan trọng ở `__free()`: thay vì cấm `free` toàn bộ khi tiến trình có DMA, hàm chỉ duyệt các trang thuộc chính vùng đang giải phóng; chỉ từ chối nếu frame của vùng đó đang bị `dma_frame_is_pinned()`, còn các vùng khác vẫn giải phóng bình thường. Trên bảng ví dụ bên phải, sau khi `free 0`, lệnh `alloc 256 3` tái sử dụng trực tiếp vùng trống trong `SMALL` mà không cần nới `sbrk`."*
* **Các hàm & file cần học kỹ để trả lời thầy:**
  * [src/libmem.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/libmem.c): `liballoc()`, `__alloc()`, `get_free_vmrg_area()`, `enlist_vm_freerg_list()`, `libfree()`, `__free()` (vòng lặp kiểm tra `dma_frame_is_pinned`), `libread()`, `libwrite()`, `pg_getval()`, `pg_setval()`.
  * [src/mm-vm.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/mm-vm.c): `get_vma_by_num()`, `get_vm_area_node_at_brk()`, `validate_overlap_vm_area()`, `inc_vma_limit()`.
  * [src/mm-memphy.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/mm-memphy.c): `MEMPHY_format()`, `MEMPHY_get_freefp()`, `MEMPHY_put_freefp()` (và khóa lá `memphy_fp_lock`).

---

## Slide 7 — Tách user/kernel qua PID và swap có rollback *(Thành — ~45 giây)*
* **Kịch bản nói:**
  > *"Để đảm bảo tách biệt User và Kernel theo đúng yêu cầu đề, phía `libmem.c` không bao giờ truyền con trỏ `pcb_t*` xuống nhân, mà chỉ gửi `caller->pid` qua `SYSCALL 17`. Vào trong `__sys_memmap()`, kernel tự tra lại PCB hợp lệ từ `running_list`, đồng thời `libsyscall()` chặn mọi lệnh user gọi trực tiếp `SYSMEM_IO_READ/WRITE`. Trên không gian kernel `krnl->mm` dùng chung, em tách bảng biến `krnl_symtbl_head` theo từng `PID` để nhiều tiến trình chạy song song không đè `rgid` của nhau; khi copy chéo user–kernel luôn giữ thứ tự khóa `mmvm_lock -> kmm_lock`.*
  > *Với cơ chế Swap trong `pg_getpage()`, em sửa từ cách xóa vội sang kiểu giao dịch: `peek_victim_page()` chọn trang cũ nhất nhưng né các frame đang bị DMA ghim; nếu lỗi ở bước swap-out hay swap-in thì rollback khôi phục dữ liệu và PTE, thành công hết mới gọi `remove_fifo_page()`."*
* **Các hàm & file cần học kỹ để trả lời thầy:**
  * [src/libstd.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/libstd.c): `libsyscall()` (chặn `SYSMEM_IO_READ/WRITE`).
  * [src/sys_mem.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/sys_mem.c): `__sys_memmap()` (`find_running_proc_by_pid`).
  * [src/libmem.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/libmem.c): `get_krnl_symrg_byid()`, `__kmalloc()`, `libkmem_copy_from_user()`, `libkmem_copy_to_user()`, `pg_getpage()`, `peek_victim_page()`, `remove_fifo_page()`, `user_rg_to_va()`, `kernel_va_to_pa()`, các hàm `_locked`.

---

## Slide 8 — Co-processor: DMA truy cập bộ nhớ (bus addressing) *(Thành — ~45 giây)*
* **Kịch bản nói:**
  > *"Bản khung ban đầu từ chối mọi yêu cầu DMA vượt qua biên 2 trang. Trong `libmem_dma_memcpy()`, em xây dựng cầu nối 2 pha để xử lý trọn vẹn các vùng lớn như vùng `LARGE`.*
  > *Đầu tiên hàm kiểm tra nguồn ở user (ngoài `__PAGEZERO`), đích ở kernel và căn lề 4 byte cho bus 32-bit của RTL. Sau đó tự cắt yêu cầu theo ranh giới trang 4 KB — như hình minh họa: yêu cầu 10.000 B tại offset 100 được tách thành 3 đoạn `3996 B`, `4096 B` và `1908 B`. Ở Pha 1, nếu trang nguồn đang ở SWAP thì kéo lên RAM trước, rồi ghim ngay cả frame nguồn lẫn đích để tránh bị swap mất giữa chừng. Sang Pha 2 mới đẩy lần lượt từng đoạn xuống hàng đợi DMA và trả về ngay cho CPU chạy tiếp."*
* **Các hàm & file cần học kỹ để trả lời thầy:**
  * [src/libmem.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/libmem.c): `libmem_dma_memcpy()`, `dma_unpin_seg_range()`.
  * [src/mm64.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/mm64.c): `mm64_dma_pin_user_page()`, `mm64_dma_pin_kernel_page()`.
  * [src/os.c](file:///d:/HK261/OS/hk261_ossim_demacOprx/src/os.c): `dma_pin_frame()`, `dma_unpin_frame()`, `dma_submit_pinned_with_id()`.

---

## Slide 9 — Các phần chưa hoàn thành *(Thành — ~30 giây)*
* **Kịch bản nói:**
  > *"Cuối cùng, nhóm xin báo cáo trung thực các giới hạn hiện tại trong hệ thống: thứ nhất, khi hết RAM lúc cấp phát mới, `vm_map_ram()` hiện báo lỗi OOM theo đúng thiết kế tùy chọn của đề (còn logic swap-in/rollback trong `pg_getpage()` đã hoàn chỉnh); thứ hai, DMA hỗ trợ chiều `user → kernel` căn lề 4 byte khớp bus 32-bit của chip RTL; thứ ba, RAM tối đa là 32 MiB do PTE dành 13 bit cho FPN, và test `os_1_mlq_paging_small_1K` có RAM 2 KB nhỏ hơn 1 trang 4 KB nên từ chối cấp phát an toàn. Sau đây nhóm xin chạy demo trực tiếp trên các test đã nêu ở cuối mỗi slide."*

---

## Slide 10 — Cảm ơn & Hỏi đáp *(Tất cả)*
* Chạy nhanh các lệnh demo ở cuối mỗi slide:
  1. `./mm64test | tail -n 12` (82/82 PASS)
  2. `./os sched`
  3. `./os os_1_mlq_paging`
  4. `./os khoi_kernel_protection_test` & `OSSIM_KERNEL_COPY_TEST=1 ./os khoi_kernel_copy_test`
  5. `OSSIM_DMA_ABCD_TEST=1 ./os khoi_dma_data_test` & `./os khoi_dma_nonblocking_test`
