# Table of Contents
1. [Declaration](#1)
1. [Combinatorial](#1)

## [Declaration](https://github.com/TomKeddie/prj-litex/blob/master/arty/usb/hw/arty-usb.py#L240)
`cfg = Signal(32)`

## [Combinatorial](https://github.com/TomKeddie/prj-litex/blob/master/arty/usb/hw/arty-usb.py#L67)
`self.comb += pll.reset.eq(platform.request("cpu_reset"))`

## [Clocked](https://github.com/TomKeddie/prj-litex/blob/master/arty/usb/hw/arty-usb.py#L123)
`self.sync += boot_1d.eq(boot)`

## Logic
#### [Inversion](https://github.com/TomKeddie/prj-litex/blob/master/arty/usb/hw/arty-usb.py#L67)
`self.comb += pll.reset.eq(~platform.request("cpu_reset"))`
#### [And](https://github.com/TomKeddie/prj-litex/blob/master/arty/usb/hw/arty-usb.py#L97)
`boot.eq(self.ctrl.storage[2] & self.ctrl.storage[3] & ~self.ctrl.storage[4] & self.ctrl.storage[5] & ~self.ctrl.storage[6] & self.ctrl.storage[7])`
#### [Or](https://github.com/TomKeddie/prj-litex/blob/master/arty/usb/hw/arty-usb.py#L267)
`reset.eq(ResetSignal() | self.reset)`

## [CSR Status](https://github.com/TomKeddie/prj-litex/blob/master/arty/usb/hw/arty-usb.py#L235)
```
self.stat1 = CSRStatus(size=8)
.
.
self.stat1.status.eq(cfg_out[0:8])
```

## [CSR Control](https://github.com/TomKeddie/prj-litex/blob/master/arty/usb/hw/arty-usb.py#L230)
```
self.cfg1 = CSRStorage(size=8)
.
.
cfg.eq(self.cfg1.storage)
```

## [Explicit Clock](https://github.com/TomKeddie/prj-litex/blob/master/arty/usb/hw/arty-usb.py#L115)
`clk = ClockSignal()`

