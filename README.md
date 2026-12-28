# DISPLAYLYRA DIY HDMI output for Luckfox Lyra using spi2hdmi module

# Sipeed SPI2HDMI (640×480 RGB565) on Luckfox Lyra Plus

Complete setup guide to drive a **Sipeed SPI2HDMI** display adapter at native **640×480 RGB565** over `/dev/spidev0.0` on a **Luckfox Lyra Plus** (Ubuntu 24.04 / Linux 6.1.99), including a virtual framebuffer kernel module (`/dev/fb1`), a windowed userspace SPI bridge, an RGB565 diagnostic test utility, and automatic `80×30` Linux console output on boot.

DIY HDMI output for Luckfox Lyra on spidev0.0 using spi2hdmi module 

<img width="1600" height="1311" alt="image" src="https://github.com/user-attachments/assets/818bdac6-6f9e-4b43-97bf-b32333d2c488" />

<img width="840" height="917" alt="image" src="https://github.com/user-attachments/assets/350bd9d1-653b-4a3c-a409-4041a9679b38" />

<img width="1080" height="500" alt="image" src="https://github.com/user-attachments/assets/7ce8abf2-676d-49ae-80b5-7b62d65da27c" />

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/b4d061b1-661a-4c7c-8db2-d867dafa9e18" />

<img width="1525" height="889" alt="image" src="https://github.com/user-attachments/assets/145f173f-6443-40f3-9d82-79bf4927dc20" />

---

## 0. Increase spidev.bufsiz to 131072 in luckfox lyra sdk dts by modifying the chosen bootargs

```
nano ./kernel-6.1/arch/arm/boot/dts/rk3506g-luckfox-lyra-plus-sd.dts


dts
chosen {
        bootargs = "earlycon=uart8250,mmio32,0xff0a0000 console=tty1 console=ttyFIQ0 storagemedia=sd root=/dev/mmcblk0p3 rootfstype=ext4 rootwait spidev.bufsiz=131072 snd_aloop.index=7 snd_aloop.use_raw_jiffies=1";
};
```

## 1. Hardware Wiring

Connect the Sipeed SPI2HDMI pins to the Luckfox Lyra Plus `RM_IO` header as follows:
While a Luckfox Lyra Plus was used really any Luckfox Lyra should work

| Sipeed SPI2HDMI Pin | Luckfox Lyra Plus Pin | GPIO / Function | Notes |
| :--- | :--- | :--- | :--- |
| **SCK** | `RM_IO5` | `SPI0_SCLK` | Hardware SPI0 clock |
| **IO0 (MOSI)** | `RM_IO6` | `SPI0_MOSI` | Hardware SPI0 data out |
| **IO1 (D/C)** | `RM_IO2` | `gpiochip0` line `2` | Data / Command select |
| **CS** | `RM_IO3` | `gpiochip0` line `3` | Manual GPIO Chip Select (held low across cmd+data) |
| **IO3** | `GND` | Ground | **Must be tied to GND before applying 5V** (4-wire SPI mode) |
| **5V** | `5V` | Power | 5V supply |
| **GND** | `GND` | Ground | Common ground |
| **RST** | *Unconnected* | — | Leave floating |

---

## 2. Prerequisites, Kernel Headers & `/etc/luckfox.cfg`

Install the build toolchain, `libgpiod` tools, console utilities (`fbset`, `kbd`), link the installed Linux kernel headers, and configure `/etc/luckfox.cfg` so `SPI0` is enabled on `RM_IO4`–`RM_IO7`:

```bash
sudo apt update
sudo apt install -y build-essential bc bison flex libssl-dev libgpiod-dev gpiod fbset kbd console-setup

sudo ln -sf /usr/src/linux-headers-`uname -r` /lib/modules/`uname -r`/build
ls -la /lib/modules/`uname -r`/build

sudo tee /etc/luckfox.cfg << 'EOF'
TP_STATUS=1
I2C2_STATUS=1
I2C2_SCL_RM_IO=1
I2C2_SDA_RM_IO=0
SPI0_STATUS=1
SPI0_SPEED=52000000
SPI0_SCLK_RM_IO=5
SPI0_MOSI_RM_IO=6
SPI0_MISO_RM_IO=7
SPI0_CS_RM_IO=4
EOF
```
*(Reboot once after modifying `/etc/luckfox.cfg` if `SPI0_STATUS=1` was not previously enabled so `/dev/spidev0.0` is initialized).*

```
sudo reboot
```
---

## 3. Virtual Framebuffer Kernel Module (`vfb_simple.ko`)

Because the Luckfox Lyra's built-in MIPI display controller claims `/dev/fb0`, this kernel module registers a zero-initialized `640×480` 16-bit RGB565 virtual framebuffer at **`/dev/fb1`** with full `mmap()` and `fbcon` support.

### 3.1 Create `Makefile` & `vfb_simple.c`

```bash
mkdir -p /home/lyra/spi2hdmi/vfb_mod && cd /home/lyra/spi2hdmi/vfb_mod

cat << 'EOF' > Makefile
obj-m += vfb_simple.o

all:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules

clean:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean
EOF

cat << 'EOF' > vfb_simple.c
#include <linux/module.h>
#include <linux/fb.h>
#include <linux/vmalloc.h>
#include <linux/mm.h>
#include <linux/uaccess.h>
#include <linux/wait.h>
#include <linux/poll.h>
#include <linux/atomic.h>

#define VFB_WIDTH  640
#define VFB_HEIGHT 480
#define VFB_BPP    16
#define VFB_SIZE   PAGE_ALIGN(VFB_WIDTH * VFB_HEIGHT * (VFB_BPP / 8))

static struct fb_info *info;
static void *vmem;
static u32 pseudo_palette[16];
static DECLARE_WAIT_QUEUE_HEAD(vfb_waitq);
static atomic_t vfb_dirty_seq = ATOMIC_INIT(0);

static void vfb_mark_dirty(void)
{
        atomic_inc(&vfb_dirty_seq);
        wake_up_interruptible(&vfb_waitq);
}

static struct fb_var_screeninfo vfb_var = {
        .xres = VFB_WIDTH,
        .yres = VFB_HEIGHT,
        .xres_virtual = VFB_WIDTH,
        .yres_virtual = VFB_HEIGHT,
        .bits_per_pixel = VFB_BPP,
        .red   = { .offset = 11, .length = 5 },
        .green = { .offset = 5,  .length = 6 },
        .blue  = { .offset = 0,  .length = 5 },
        .pixclock = 108695, /* ~30 Hz refresh hint for 640x480 */
        .activate = FB_ACTIVATE_NOW,
};

static struct fb_fix_screeninfo vfb_fix = {
        .id = "spi2hdmi_fb",
        .type = FB_TYPE_PACKED_PIXELS,
        .visual = FB_VISUAL_TRUECOLOR,
        .line_length = VFB_WIDTH * (VFB_BPP / 8),
        .smem_len = VFB_SIZE,
        .accel = FB_ACCEL_NONE,
};

static ssize_t vfb_read(struct fb_info *fb, char __user *buf,
                        size_t count, loff_t *ppos)
{
        unsigned long p = *ppos;
        if (p >= VFB_SIZE)
                return 0;
        if (count > VFB_SIZE - p)
                count = VFB_SIZE - p;
        if (copy_to_user(buf, (char *)vmem + p, count))
                return -EFAULT;
        *ppos += count;
        return count;
}

static ssize_t vfb_write(struct fb_info *fb, const char __user *buf,
                         size_t count, loff_t *ppos)
{
        unsigned long p = *ppos;
        if (p >= VFB_SIZE)
                return -ENOSPC;
        if (count > VFB_SIZE - p)
                count = VFB_SIZE - p;
        if (copy_from_user((char *)vmem + p, buf, count))
                return -EFAULT;
        *ppos += count;
        vfb_mark_dirty();
        return count;
}

static int vfb_setcolreg(unsigned regno, unsigned red, unsigned green,
                         unsigned blue, unsigned transp, struct fb_info *fb)
{
        if (regno >= 16)
                return -EINVAL;
        ((u32 *)fb->pseudo_palette)[regno] =
                ((red >> 11) << 11) | ((green >> 10) << 5) | (blue >> 11);
        return 0;
}

static void vfb_fillrect(struct fb_info *fb, const struct fb_fillrect *rect)
{
        sys_fillrect(fb, rect);
        vfb_mark_dirty();
}

static void vfb_copyarea(struct fb_info *fb, const struct fb_copyarea *area)
{
        sys_copyarea(fb, area);
        vfb_mark_dirty();
}

static void vfb_imageblit(struct fb_info *fb, const struct fb_image *image)
{
        sys_imageblit(fb, image);
        vfb_mark_dirty();
}

static __poll_t vfb_poll(struct fb_info *fb, struct file *file, poll_table *wait)
{
        poll_wait(file, &vfb_waitq, wait);
        return EPOLLIN | EPOLLRDNORM;
}

static int vfb_mmap(struct fb_info *fb, struct vm_area_struct *vma)
{
        return remap_vmalloc_range(vma, (void *)fb->screen_base, vma->vm_pgoff);
}

static const struct fb_ops vfb_ops = {
        .owner        = THIS_MODULE,
        .fb_read      = vfb_read,
        .fb_write     = vfb_write,
        .fb_setcolreg = vfb_setcolreg,
        .fb_fillrect  = vfb_fillrect,
        .fb_copyarea  = vfb_copyarea,
        .fb_imageblit = vfb_imageblit,
        .fb_poll      = vfb_poll,
        .fb_mmap      = vfb_mmap,
};

static int __init vfb_init(void)
{
        vmem = vmalloc_user(VFB_SIZE);
        if (!vmem)
                return -ENOMEM;

        memset(vmem, 0, VFB_SIZE);

        info = framebuffer_alloc(0, NULL);
        if (!info) {
                vfree(vmem);
                return -ENOMEM;
        }

        info->screen_base = (char __iomem *)vmem;
        info->screen_size = VFB_SIZE;
        info->fbops = &vfb_ops;
        info->var = vfb_var;
        info->fix = vfb_fix;
        info->pseudo_palette = pseudo_palette;

        if (register_framebuffer(info) < 0) {
                framebuffer_release(info);
                vfree(vmem);
                return -EINVAL;
        }

        pr_info("SPI2HDMI: registered /dev/fb%d (%dx%d RGB565, 30Hz)\n",
                info->node, VFB_WIDTH, VFB_HEIGHT);
        return 0;
}

static void __exit vfb_exit(void)
{
        unregister_framebuffer(info);
        framebuffer_release(info);
        vfree(vmem);
}

module_init(vfb_init);
module_exit(vfb_exit);
MODULE_LICENSE("GPL");
EOF
```

### 3.2 Compile, Install & Auto-Load on Boot

```bash
cd /home/lyra/spi2hdmi/vfb_mod
make
sudo cp vfb_simple.ko /lib/modules/`uname -r`/
sudo depmod -a
echo "vfb_simple" | sudo tee /etc/modules-load.d/vfb_simple.conf
sudo modprobe vfb_simple

# Verify /dev/fb1 was registered (640x480 RGB565)
ls -l /dev/fb*
dmesg | grep SPI2HDMI
```

---

## 4. Windowed Userspace SPI Bridge (`spi2hdmi-bridge`)

Key design details for Rockchip RK3506 + Sipeed SPI2HDMI:
* **SPI Mode & Speed:** `SPI_MODE_0` (`CPOL=0, CPHA=0`), `1 MHz` initialization commands (`0x88 0x00` for 1× `640×480` scale, `0x3A 0x55` for RGB565, `0x29` Display ON), and `50 MHz` pixel streaming.
* **Manual GPIO `CS` (`RM_IO3`) + `D/C` (`RM_IO2`):** Keeps `CS` held continuously LOW across multi-byte command + parameter transfers without triggering Rockchip `SPI_NO_CS` driver errors.
* **Single-Scanline Windowing (`BAND_LINES 1`):** Transfers `1,280` bytes per scanline (`< 4096`-byte Rockchip `spidev` buffer limit) with dirty-line tracking and RGB565 endian byte-swapping.

### 4.1 Create `spi2hdmi_bridge.c`

```bash
mkdir -p /home/lyra/spi2hdmi/bridge && cd /home/lyra/spi2hdmi/bridge

cat << 'EOF' > spi2hdmi_bridge.c
#include <fcntl.h>
#include <linux/gpio.h>
#include <linux/spi/spidev.h>
#include <poll.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/ioctl.h>
#include <sys/mman.h>
#include <unistd.h>

#define W 640
#define H 480
#define BAND_LINES 80
#define SPI_MODE   SPI_MODE_0
#define SPI_SPEED  50000000
#define INIT_SPEED 1000000
#define DC_LINE    2 /* RM_IO2 */
#define CS_LINE    3 /* RM_IO3 */

static int spi_fd, gpio_lines_fd;

static void set_pins(uint8_t dc, uint8_t cs)
{
        struct gpiohandle_data data = { .values = { dc, cs } };
        ioctl(gpio_lines_fd, GPIOHANDLE_SET_LINE_VALUES_IOCTL, &data);
}

static void spi_write_buf_spd(const uint8_t *buf, size_t len, uint32_t spd)
{
        struct spi_ioc_transfer tr = {
                .tx_buf = (unsigned long)buf,
                .len = len,
                .speed_hz = spd,
                .bits_per_word = 8,
        };
        if (ioctl(spi_fd, SPI_IOC_MESSAGE(1), &tr) < 0)
                perror("SPI_IOC_MESSAGE");
}

#define spi_write_buf(b, l) spi_write_buf_spd((b), (l), SPI_SPEED)

static void send_cmd_spd(uint8_t cmd, const uint8_t *data, size_t len, uint32_t spd)
{
        set_pins(0, 0);
        spi_write_buf_spd(&cmd, 1, spd);
        if (len > 0) {
                set_pins(1, 0);
                spi_write_buf_spd(data, len, spd);
        }
        set_pins(1, 1);
}

#define send_cmd(c, d, l) send_cmd_spd((c), (d), (l), SPI_SPEED)

int main(int argc, char **argv)
{
        const char *spi_dev  = (argc > 1) ? argv[1] : "/dev/spidev0.0";
        const char *fb_dev   = (argc > 2) ? argv[2] : "/dev/fb1";
        const char *gpio_dev = (argc > 3) ? argv[3] : "/dev/gpiochip0";

        int chip_fd = open(gpio_dev, O_RDWR);
        if (chip_fd < 0) { perror("open gpiochip"); return 1; }

        struct gpiohandle_request req;
        memset(&req, 0, sizeof(req));
        req.lineoffsets[0] = DC_LINE;
        req.lineoffsets[1] = CS_LINE;
        req.default_values[0] = 0;
        req.default_values[1] = 1;
        req.flags = GPIOHANDLE_REQUEST_OUTPUT;
        req.lines = 2;
        strcpy(req.consumer_label, "spi2hdmi-dc-cs");

        if (ioctl(chip_fd, GPIO_GET_LINEHANDLE_IOCTL, &req) < 0) {
                perror("GPIO_GET_LINEHANDLE_IOCTL");
                return 1;
        }
        gpio_lines_fd = req.fd;
        close(chip_fd);

        spi_fd = open(spi_dev, O_RDWR);
        if (spi_fd < 0) { perror("open spidev"); return 1; }

        uint8_t mode = SPI_MODE;
        uint8_t bits = 8;
        uint32_t speed = SPI_SPEED;
        ioctl(spi_fd, SPI_IOC_WR_MODE, &mode);
        ioctl(spi_fd, SPI_IOC_WR_BITS_PER_WORD, &bits);
        ioctl(spi_fd, SPI_IOC_WR_MAX_SPEED_HZ, &speed);

        usleep(200000);
        uint8_t zoom = 0x00, fmt = 0x55;
        uint8_t caset[4] = { 0, 0, (W - 1) >> 8, (W - 1) & 0xFF };
        for (int k = 0; k < 2; k++) {
                send_cmd_spd(0x88, &zoom, 1, INIT_SPEED); usleep(5000);
                send_cmd_spd(0x3A, &fmt, 1, INIT_SPEED);  usleep(5000);
                send_cmd_spd(0x29, NULL, 0, INIT_SPEED);  usleep(5000);
                send_cmd_spd(0x2A, caset, 4, INIT_SPEED); usleep(5000);
        }

        int fb_fd = open(fb_dev, O_RDONLY);
        if (fb_fd < 0) { perror("open framebuffer"); return 1; }

        size_t fb_bytes = W * H * 2;
        uint8_t *fb = mmap(NULL, fb_bytes, PROT_READ, MAP_SHARED, fb_fd, 0);
        if (fb == MAP_FAILED) { perror("mmap"); return 1; }

        uint8_t *shadow = calloc(1, fb_bytes);
        uint8_t *band_buf = malloc(BAND_LINES * W * 2);
        memset(shadow, 0xAA, fb_bytes);

        struct pollfd pfd = { .fd = fb_fd, .events = POLLIN };

        while (1) {
                int expected_y = -1;
                int streaming = 0;
                int had_dirty = 0;

                for (int y = 0; y < H; y += BAND_LINES) {
                        size_t offset = y * W * 2;
                        size_t chunk  = BAND_LINES * W * 2;

                        if (memcmp(fb + offset, shadow + offset, chunk) == 0) {
                                if (streaming) {
                                        set_pins(1, 1);
                                        streaming = 0;
                                }
                                continue;
                        }

                        had_dirty = 1;
                        memcpy(shadow + offset, fb + offset, chunk);

                        const uint16_t *src = (const uint16_t *)(shadow + offset);
                        uint16_t *dst = (uint16_t *)band_buf;
                        for (size_t i = 0; i < (chunk / 2); i++)
                                dst[i] = __builtin_bswap16(src[i]);

                        if (!streaming || y != expected_y) {
                                if (streaming) set_pins(1, 1);
                                uint8_t raset[4] = { y >> 8, y & 0xFF, (H - 1) >> 8, (H - 1) & 0xFF };
                                uint8_t ramwr = 0x2C;
                                send_cmd(0x2B, raset, 4);
                                set_pins(0, 0);
                                spi_write_buf(&ramwr, 1);
                                set_pins(1, 0);
                                streaming = 1;
                        }

                        spi_write_buf(band_buf, chunk);
                        expected_y = y + BAND_LINES;
                }

                if (streaming) {
                        set_pins(1, 1);
                }

                /* If frame was dirty, loop immediately for max FPS; otherwise wake on fb write or 8ms mmap check */
                if (!had_dirty) {
                        poll(&pfd, 1, 8);
                }
        }
        return 0;
}
EOF
```

### 4.2 Compile & Install

```bash
cd /home/lyra/spi2hdmi/bridge
gcc -O2 spi2hdmi_bridge.c -o spi2hdmi-bridge
sudo cp spi2hdmi-bridge /usr/local/bin/
```

---

## 5. RGB565 Diagnostic Test Utility (`fbtest`)

Standalone test utility that draws a `640×480` white border, **RED**, **GREEN**, and **BLUE** color boxes, plus **Yellow** and **Cyan** banners onto `/dev/fb1`.

### 5.1 Create and compile `fbtest.c`

```bash
mkdir -p /home/lyra/spi2hdmi/test && cd /home/lyra/spi2hdmi/test

cat << 'EOF' > fbtest.c
#include <fcntl.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mman.h>
#include <unistd.h>

#define W 640
#define H 480

#define C_BLACK   0x0000
#define C_WHITE   0xFFFF
#define C_RED     0xF800
#define C_GREEN   0x07E0
#define C_BLUE    0x001F
#define C_YELLOW  0xFFE0
#define C_CYAN    0x07FF

static const struct { char ch; uint8_t rows[7]; } font5x7[] = {
	{'A', {0x0E,0x11,0x11,0x1F,0x11,0x11,0x11}},
	{'B', {0x1E,0x11,0x11,0x1E,0x11,0x11,0x1E}},
	{'C', {0x0E,0x11,0x10,0x10,0x10,0x11,0x0E}},
	{'D', {0x1C,0x12,0x11,0x11,0x11,0x12,0x1C}},
	{'E', {0x1F,0x10,0x10,0x1E,0x10,0x10,0x1F}},
	{'F', {0x1F,0x10,0x10,0x1E,0x10,0x10,0x10}},
	{'G', {0x0E,0x11,0x10,0x17,0x11,0x11,0x0F}},
	{'H', {0x11,0x11,0x11,0x1F,0x11,0x11,0x11}},
	{'I', {0x0E,0x04,0x04,0x04,0x04,0x04,0x0E}},
	{'K', {0x11,0x12,0x14,0x18,0x14,0x12,0x11}},
	{'L', {0x10,0x10,0x10,0x10,0x10,0x10,0x1F}},
	{'M', {0x11,0x1B,0x15,0x15,0x11,0x11,0x11}},
	{'N', {0x11,0x19,0x15,0x13,0x11,0x11,0x11}},
	{'O', {0x0E,0x11,0x11,0x11,0x11,0x11,0x0E}},
	{'P', {0x1E,0x11,0x11,0x1E,0x10,0x10,0x10}},
	{'R', {0x1E,0x11,0x11,0x1E,0x14,0x12,0x11}},
	{'S', {0x0F,0x10,0x10,0x0E,0x01,0x01,0x1E}},
	{'T', {0x1F,0x04,0x04,0x04,0x04,0x04,0x04}},
	{'U', {0x11,0x11,0x11,0x11,0x11,0x11,0x0E}},
	{'W', {0x11,0x11,0x11,0x15,0x15,0x1B,0x11}},
	{'X', {0x11,0x11,0x0A,0x04,0x0A,0x11,0x11}},
	{'Y', {0x11,0x11,0x0A,0x04,0x04,0x04,0x04}},
	{'0', {0x0E,0x11,0x13,0x15,0x19,0x11,0x0E}},
	{'2', {0x0E,0x11,0x01,0x02,0x04,0x08,0x1F}},
	{'4', {0x02,0x06,0x0A,0x12,0x1F,0x02,0x02}},
	{'5', {0x1F,0x10,0x1E,0x01,0x01,0x11,0x0E}},
	{'6', {0x06,0x08,0x10,0x1E,0x11,0x11,0x0E}},
	{'8', {0x0E,0x11,0x11,0x0E,0x11,0x11,0x0E}},
	{' ', {0x00,0x00,0x00,0x00,0x00,0x00,0x00}},
};

static void fill_rect(uint16_t *fb, int x0, int y0, int w, int h, uint16_t color)
{
	for (int y = y0; y < y0 + h && y < H; y++) {
		for (int x = x0; x < x0 + w && x < W; x++) {
			if (x >= 0 && y >= 0)
				fb[y * W + x] = color;
		}
	}
}

static void draw_char(uint16_t *fb, int x0, int y0, char c, int scale, uint16_t color)
{
	const uint8_t *rows = NULL;
	for (size_t i = 0; i < sizeof(font5x7) / sizeof(font5x7[0]); i++) {
		if (font5x7[i].ch == c) {
			rows = font5x7[i].rows;
			break;
		}
	}
	if (!rows)
		return;

	for (int r = 0; r < 7; r++) {
		for (int col = 0; col < 5; col++) {
			if (rows[r] & (1 << (4 - col)))
				fill_rect(fb, x0 + col * scale, y0 + r * scale, scale, scale, color);
		}
	}
}

static void draw_text_centered(uint16_t *fb, int box_x, int box_y, int box_w, int box_h,
			       const char *str, int scale, uint16_t color)
{
	int len = (int)strlen(str);
	int text_w = len * (6 * scale) - scale;
	int text_h = 7 * scale;
	int x = box_x + (box_w - text_w) / 2;
	int y = box_y + (box_h - text_h) / 2;

	for (int i = 0; i < len; i++)
		draw_char(fb, x + i * (6 * scale), y, str[i], scale, color);
}

int main(int argc, char **argv)
{
	const char *fb_dev = (argc > 1) ? argv[1] : "/dev/fb1";
	int fd = open(fb_dev, O_RDWR);
	if (fd < 0) {
		perror("open fb");
		return 1;
	}

	uint16_t *fb = mmap(NULL, W * H * 2, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
	if (fb == MAP_FAILED) {
		perror("mmap");
		return 1;
	}

	fill_rect(fb, 0, 0, W, H, C_WHITE);
	fill_rect(fb, 6, 6, W - 12, H - 12, C_BLACK);

	fill_rect(fb, 18,  18, 190, 150, C_RED);
	draw_text_centered(fb, 18,  18, 190, 150, "RED", 4, C_WHITE);

	fill_rect(fb, 225, 18, 190, 150, C_GREEN);
	draw_text_centered(fb, 225, 18, 190, 150, "GREEN", 4, C_BLACK);

	fill_rect(fb, 432, 18, 190, 150, C_BLUE);
	draw_text_centered(fb, 432, 18, 190, 150, "BLUE", 4, C_WHITE);

	fill_rect(fb, 18, 186, 604, 128, C_YELLOW);
	draw_text_centered(fb, 18, 186, 604, 128, "LUCKFOX LYRA 640X480", 4, C_BLACK);

	fill_rect(fb, 18, 332, 604, 128, C_CYAN);
	draw_text_centered(fb, 18, 332, 604, 128, "SPI2HDMI RGB565 TEST", 4, C_BLACK);

	munmap(fb, W * H * 2);
	close(fd);
	return 0;
}
EOF

gcc -O2 fbtest.c -o fbtest
```

---

## 6. Auto-Start Systemd Service & `80×30` Linux Console

Configure `/etc/systemd/system/spi2hdmi.service` to wait for `/dev/spidev0.0` and `/dev/fb1`, launch `spi2hdmi-bridge`, map `/dev/tty1` to `/dev/fb1`, apply the `8×16` VGA console font (`80×30` characters), and restart `getty@tty1` cleanly on boot:

```bash
sudo tee /etc/default/console-setup << 'EOF'
ACTIVE_CONSOLES="/dev/tty[1-6]"
CHARMAP="UTF-8"
CODESET="Lat15"
FONTFACE="VGA"
FONTSIZE="8x16"
EOF

sudo tee /etc/systemd/system/spi2hdmi.service << 'EOF'
[Unit]
Description=Sipeed SPI2HDMI Framebuffer Bridge
After=systemd-modules-load.service systemd-udev-settle.service systemd-user-sessions.service

[Service]
ExecStartPre=/bin/sh -c 'for i in $(seq 1 30); do [ -c /dev/spidev0.0 ] && [ -c /dev/fb1 ] && exit 0; sleep 0.2; done; exit 1'
ExecStart=/usr/local/bin/spi2hdmi-bridge /dev/spidev0.0 /dev/fb1 /dev/gpiochip0
ExecStartPost=/bin/sh -c 'sleep 1 && /usr/bin/dmesg -n 1 && /usr/bin/con2fbmap 1 1 && /usr/bin/setfont -C /dev/tty1 /usr/share/consolefonts/Lat15-VGA16.psf.gz && /bin/systemctl restart getty@tty1.service'
Restart=always
RestartSec=1

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now spi2hdmi.service
```

---

## 7. Quick Diagnostics & Verification

```bash
# Check /dev/spidev0.0 and /dev/fb1 nodes
ls -l /dev/spidev0.0 /dev/fb*

# Verify vfb_simple kernel module is loaded
lsmod | grep vfb_simple

# Verify GPIO lines 2 (D/C) and 3 (CS) are claimed by spi2hdmi-dc-cs
sudo gpioinfo gpiochip0 | grep -E "line\s+(2|3):"

# Check systemd bridge service status
sudo systemctl status spi2hdmi.service --no-pager -l

# Run fbtest
sudo systemctl stop getty@tty1.service
sudo con2fbmap 1 0 2>/dev/null || true
sudo /home/lyra/spi2hdmi/test/fbtest /dev/fb1

# Restore `80×30` Ubuntu Login Console
sudo con2fbmap 1 1
sudo setfont -C /dev/tty1 /usr/share/consolefonts/Lat15-VGA16.psf.gz 2>/dev/null || true
sudo systemctl start getty@tty1.service

# Sweet Test

cd ~/spi2hdmi/speeds

cat << 'EOF' > spi2hdmi_sweep_test.c
#include <fcntl.h>
#include <linux/gpio.h>
#include <linux/spi/spidev.h>
#include <signal.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/ioctl.h>
#include <time.h>
#include <unistd.h>

#define W 640
#define H 480
#define BAND_LINES 80
#define STEP_SEC   30.0
#define SPI_MODE   SPI_MODE_0
#define INIT_SPEED 1000000
#define CMD_SPEED  10000000
#define DC_LINE    2 /* RM_IO2 */
#define CS_LINE    3 /* RM_IO3 */

static int spi_fd, gpio_lines_fd;
static volatile int keep_running = 1;

void handle_sigint(int sig) { (void)sig; keep_running = 0; }

static double get_time_sec(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec + ts.tv_nsec * 1e-9;
}

static void set_pins(uint8_t dc, uint8_t cs) {
    struct gpiohandle_data data = { .values = { dc, cs } };
    ioctl(gpio_lines_fd, GPIOHANDLE_SET_LINE_VALUES_IOCTL, &data);
}

static void spi_write_buf_spd(const uint8_t *buf, size_t len, uint32_t spd) {
    struct spi_ioc_transfer tr = {
        .tx_buf = (unsigned long)buf, .len = len, .speed_hz = spd, .bits_per_word = 8
    };
    if (ioctl(spi_fd, SPI_IOC_MESSAGE(1), &tr) < 0) perror("SPI_IOC_MESSAGE");
}

static void send_cmd_spd(uint8_t cmd, const uint8_t *data, size_t len, uint32_t spd) {
    set_pins(0, 0);
    spi_write_buf_spd(&cmd, 1, spd);
    if (len > 0) { set_pins(1, 0); spi_write_buf_spd(data, len, spd); }
    set_pins(1, 1);
}

static void init_fpga(void) {
    uint8_t zoom = 0x00, fmt = 0x55;
    uint8_t ca[4] = {0, 0, (W - 1) >> 8, (W - 1) & 0xFF};
    for (int k = 0; k < 2; k++) {
        send_cmd_spd(0x88, &zoom, 1, INIT_SPEED); usleep(5000);
        send_cmd_spd(0x3A, &fmt, 1, INIT_SPEED);  usleep(5000);
        send_cmd_spd(0x29, NULL, 0, INIT_SPEED);  usleep(5000);
        send_cmd_spd(0x2A, ca, 4, INIT_SPEED);    usleep(5000);
    }
}

static const uint8_t font5x7[][5] = {
    {0x3E,0x51,0x49,0x45,0x3E}, {0x00,0x42,0x7F,0x40,0x00}, {0x42,0x61,0x51,0x49,0x46},
    {0x21,0x41,0x45,0x4B,0x31}, {0x18,0x14,0x12,0x7F,0x10}, {0x27,0x45,0x45,0x45,0x39},
    {0x3C,0x4A,0x49,0x49,0x30}, {0x01,0x71,0x09,0x05,0x03}, {0x36,0x49,0x49,0x49,0x36},
    {0x06,0x49,0x49,0x29,0x1E}, {0x00,0x60,0x60,0x00,0x00}, {0x7F,0x02,0x0C,0x02,0x7F},
    {0x7F,0x08,0x08,0x08,0x7F}, {0x44,0x64,0x54,0x4C,0x44}, {0x46,0x49,0x49,0x49,0x31},
    {0x01,0x01,0x7F,0x01,0x01}, {0x7F,0x49,0x49,0x49,0x41}, {0x3E,0x41,0x41,0x41,0x22},
    {0x3E,0x41,0x41,0x41,0x3E}, {0x7F,0x09,0x09,0x09,0x06}, {0x7F,0x40,0x40,0x40,0x40},
    {0x00,0x00,0x00,0x00,0x00}
};

static int char_idx(char c) {
    if (c >= '0' && c <= '9') return c - '0';
    switch (c) {
        case '.': return 10; case 'M': return 11; case 'H': return 12; case 'z': return 13;
        case 'S': return 14; case 'T': return 15; case 'E': return 16; case 'C': return 17;
        case 'O': return 18; case 'P': return 19; case 'L': return 20; default:  return 21;
    }
}

static void draw_text(uint16_t *fb, int x, int y, const char *str, int sc, uint16_t fg, uint16_t bg) {
    for (int i = 0; str[i]; i++) {
        int idx = char_idx(str[i]);
        for (int c = 0; c < 6; c++) {
            uint8_t bits = (c < 5) ? font5x7[idx][c] : 0;
            for (int r = 0; r < 8; r++) {
                uint16_t col = (bits & (1 << r)) ? fg : bg;
                for (int sy = 0; sy < sc; sy++)
                    for (int sx = 0; sx < sc; sx++) {
                        int px = x + (i * 6 + c) * sc + sx, py = y + r * sc + sy;
                        if (px >= 0 && px < W && py >= 0 && py < H) fb[py * W + px] = col;
                    }
            }
        }
    }
}

static void render_frame(uint16_t *fb, int frame, const char *label) {
    const uint16_t bars[8] = {0xFFFF, 0xFFE0, 0x07FF, 0x07E0, 0xF81F, 0xF800, 0x001F, 0x0000};
    for (int y = 0; y < H; y++) {
        for (int x = 0; x < W; x++) {
            if (y < 240) fb[y * W + x] = bars[(x * 8) / W];
            else if (y < 360) fb[y * W + x] = ((x + y) & 1) ? 0xFFFF : 0x0000;
            else {
                int pos = (frame * 12) % W;
                fb[y * W + x] = (abs(x - pos) < 12) ? 0xF800 : (((x / 16) % 2) ? 0x4208 : 0x2104);
            }
        }
    }
    for (int y = 12; y < 56; y++)
        for (int x = 12; x < 430; x++) fb[y * W + x] = 0x0000;
    draw_text(fb, 20, 20, label, 4, 0xFFE0, 0x0000);
}

static void push_frame(uint16_t *fb, uint16_t *shadow, uint8_t *band_buf, uint32_t pix_spd, int full) {
    int expected_y = -1;
    int streaming = 0;

    for (int y = 0; y < H; y += BAND_LINES) {
        size_t off = y * W * 2, chunk = BAND_LINES * W * 2;
        if (!full && memcmp((uint8_t *)fb + off, (uint8_t *)shadow + off, chunk) == 0) {
            if (streaming) {
                set_pins(1, 1);
                streaming = 0;
            }
            continue;
        }
        memcpy((uint8_t *)shadow + off, (uint8_t *)fb + off, chunk);
        const uint16_t *src = (const uint16_t *)((uint8_t *)shadow + off);
        uint16_t *dst = (uint16_t *)band_buf;
        for (size_t i = 0; i < (chunk / 2); i++) dst[i] = __builtin_bswap16(src[i]);

        if (!streaming || y != expected_y) {
            if (streaming) set_pins(1, 1);
            uint8_t raset[4] = {y >> 8, y & 0xFF, (H - 1) >> 8, (H - 1) & 0xFF};
            uint8_t ramwr = 0x2C;
            send_cmd_spd(0x2B, raset, 4, CMD_SPEED);
            set_pins(0, 0); spi_write_buf_spd(&ramwr, 1, CMD_SPEED);
            set_pins(1, 0);
            streaming = 1;
        }

        spi_write_buf_spd(band_buf, chunk, pix_spd);
        expected_y = y + BAND_LINES;
    }

    if (streaming) {
        set_pins(1, 1);
    }
}

int main(int argc, char **argv) {
    const char *spi_dev = (argc > 1) ? argv[1] : "/dev/spidev0.0";
    const char *gpio_dev = (argc > 2) ? argv[2] : "/dev/gpiochip0";
    signal(SIGINT, handle_sigint);

    int chip_fd = open(gpio_dev, O_RDWR);
    if (chip_fd < 0) { perror("gpiochip"); return 1; }
    struct gpiohandle_request req = {
        .lineoffsets = {DC_LINE, CS_LINE}, .default_values = {0, 1},
        .flags = GPIOHANDLE_REQUEST_OUTPUT, .lines = 2, .consumer_label = "spi2hdmi-sweep"
    };
    if (ioctl(chip_fd, GPIO_GET_LINEHANDLE_IOCTL, &req) < 0) { perror("gpio line"); return 1; }
    gpio_lines_fd = req.fd; close(chip_fd);

    spi_fd = open(spi_dev, O_RDWR);
    if (spi_fd < 0) { perror("spidev"); return 1; }
    uint8_t mode = SPI_MODE, bits = 8;
    ioctl(spi_fd, SPI_IOC_WR_MODE, &mode);
    ioctl(spi_fd, SPI_IOC_WR_BITS_PER_WORD, &bits);

    usleep(200000);
    init_fpga();

    size_t fb_bytes = W * H * 2;
    uint16_t *fb = malloc(fb_bytes), *shadow = malloc(fb_bytes);
    uint8_t *band_buf = malloc(BAND_LINES * W * 2);
    uint32_t speeds[] = {50000000};
    int num_speeds = sizeof(speeds) / sizeof(speeds[0]);

    for (int s = 0; s < num_speeds && keep_running; s++) {
        uint32_t req_spd = speeds[s], act_spd = 0;
        ioctl(spi_fd, SPI_IOC_WR_MAX_SPEED_HZ, &req_spd);
        ioctl(spi_fd, SPI_IOC_RD_MAX_SPEED_HZ, &act_spd);
        printf(">>> STEP %d/%d: Req %.1f MHz | Actual %.1f MHz (%.0fs) <<<\n",
               s + 1, num_speeds, req_spd / 1e6, act_spd / 1e6, STEP_SEC);
        init_fpga();
        double t0 = get_time_sec();
        int frame = 0;
        while (keep_running) {
            double el = get_time_sec() - t0;
            if (el >= STEP_SEC) break;
            char label[32];
            snprintf(label, sizeof(label), "%.1fMHz %02dS", act_spd / 1e6, (int)STEP_SEC - (int)el);
            render_frame(fb, frame, label);
            push_frame(fb, shadow, band_buf, act_spd, frame == 0);
            frame++;
        }
        printf("    Done %.1f MHz: %d frames (%.2f FPS)\n", act_spd / 1e6, frame, frame / STEP_SEC);
    }

    uint32_t safe_spd = 25000000;
    ioctl(spi_fd, SPI_IOC_WR_MAX_SPEED_HZ, &safe_spd);
    init_fpga();
    render_frame(fb, 0, "TEST COMPLETE");
    push_frame(fb, shadow, band_buf, safe_spd, 1);
    printf("\n>>> ALL STEPS FINISHED - TEST COMPLETE displayed on HDMI <<<\n");

    free(fb); free(shadow); free(band_buf); close(gpio_lines_fd); close(spi_fd);
    return 0;
}
EOF

sudo systemctl stop spi2hdmi.service
gcc -O3 -mcpu=cortex-a7 -mfpu=neon-vfpv4 spi2hdmi_sweep_test.c -o spi2hdmi_sweep_test
sudo ./spi2hdmi_sweep_test /dev/spidev0.0 /dev/gpiochip0
sudo systemctl start spi2hdmi.service

```

---

## Requires

My rk3506-ubuntu OS

https://github.com/markbirss/rk3506-ubuntu/tree/luckfox-bpi

The picocalc variant will still need some modification (todo)

https://github.com/markbirss/rk3506-ubuntu-luckfox-lyra-w-picocalc

SPI2HDMI Module

https://www.aliexpress.com/item/1005010430090364.html

The current batch is sold out. Stock is expected to be restored around January 10 2027.

https://shop.sipeed.com/store/SPI2HDMI

Further Reading

https://wiki.sipeed.com/hardware/en/modules/spi2hdmi/spi2hdmi.html


---

## ⚠️ Disclaimer
> **Warning:** Use of this repository is at your own risk. The project developer accept no liability for hardware damage, malfunctions, or safety hazards resulting from replication.

---

## ☕ Support My Work
If this open hardware project brings utility to you, consider supporting my design pipeline!

[![Buy Me A Coffee](https://img.shields.io/badge/buy_me_a_coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/mark.birss)
