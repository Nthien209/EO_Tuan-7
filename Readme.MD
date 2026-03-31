## Xây dựng driver giao tiếp phần cứng cơ bản

### Driver Basic – Bài 1

#### Cấu trúc thư mục
```text
~/driver_basic/
├─ step1_basic_driver/
├─ src/ # Chứa file code gốc
└─ Makefile
```

#### Các bước thực hiện

#### 1. Tạo folder và file driver
```bash
mkdir -p ~/driver_basic/step1_basic_driver
vim basic_driver.c  # Sau đó viết code cho driver tại đây
```

#### 2. Tạo Makefile
```bash
vim Makefile
```

#### Nội dung Makefile:
```make
obj-m += basic_driver.o
KDIR := /lib/modules/$(shell uname -r)/build
PWD := $(shell pwd)

build:
	make -C $(KDIR) M=$(PWD) modules

clean:
	make -C $(KDIR) M=$(PWD) clean
```

#### 4. Build driver
```bash
make build
```

#### File sinh ra cần có:
```text
basic_driver.ko
basic_driver.o
basic_driver.mod.c
```

#### 5. Nạp driver và kiểm tra log
```bash
sudo insmod basic_driver.ko
sudo dmesg | tail
```

#### Log sẽ hiển thị:
```text
Driver init
Major number: XXX
```

#### 6. Tạo device file tạm
```bash
sudo mknod /dev/bbb_device c XXX 0
sudo chmod 666 /dev/bbb_device
```

#### 7. Test driver
```bash
echo "hello" > /dev/bbb_device
cat /dev/bbb_device
```

---

### Driver Basic – Bài 2 (Auto Major/Minor)

#### Cấu trúc thư mục: 
```text
~/driver_basic/
├─ step2_auto_device/
   ├─ basic_driver.c   # copy từ step1 và chỉnh sửa
   └─ Makefile         # copy từ step1
```

#### Các bước thực hiện
- Lặp lại các bước tương tự Bài 1, thay đổi code driver:
  - Chỉnh sửa để tự động cấp phát **major + minor**.  
  - Thêm **cdev** và **file operations** (open, read, write, release).

---

### Driver Basic – Bài 3 (Auto /dev + RW)

#### Cấu trúc thư mục
```text
~/driver_basic/
├─ step3_auto_device_rw/
   ├─ basic_driver.c   # copy từ step2 và chỉnh sửa
   └─ Makefile         # copy từ step1
```

#### Các bước thực hiện
- Lặp lại các bước tương tự Bài 1, thay đổi code driver:  
  - Thêm **class** và **device** để tự động sinh `/dev/bbb_device`.  
  - Hỗ trợ **read/write** cơ bản với buffer trong kernel.  
  - **Lưu ý:** do tự động tạo device, không cần dùng `mknod` nữa.

#### Test write
```bash
echo "hello" | sudo tee /dev/bbb_device
```

#### Test read
```bash
cat /dev/bbb_device
```

---

### Driver Basic – Bài 4 (User ↔ Kernel RW)

#### Cấu trúc thư mục
```text
~/driver_basic/
├─ step4_user_kernel_rw/
   ├─ basic_driver.c   # copy từ step3 và chỉnh sửa
   └─ Makefile         # copy từ step1
```

#### Các bước thực hiện
- Lặp lại các bước tương tự Bài 1, thay đổi code driver:  
  - Hỗ trợ **user → kernel write**: nhận lệnh bật/tắt LED (`1/0`).  
  - Hỗ trợ **kernel → user read**: trả trạng thái LED.  
  - Tự động tạo `/dev/bbb_device` và buffer kernel.

#### Test WRITE (user → kernel)
```bash
echo "1" | sudo tee /dev/bbb_device   # LED ON
echo "0" | sudo tee /dev/bbb_device   # LED OFF
```

#### Test READ (kernel → user)
```bash
cat /dev/bbb_device
```

Output:
```text
LED = 0
```