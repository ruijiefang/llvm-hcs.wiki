du -ah ./ | grep -v "/$" | sort -rh | grep qemu-system
```

66M     ./aarch64-softmmu/qemu-system-aarch64
59M     ./mips64-softmmu/qemu-system-mips64
59M     ./mips64el-softmmu/qemu-system-mips64el
58M     ./mips-softmmu/qemu-system-mips
58M     ./mipsel-softmmu/qemu-system-mipsel
58M     ./arm-softmmu/qemu-system-arm
55M     ./ppc64-softmmu/qemu-system-ppc64
51M     ./ppc-softmmu/qemu-system-ppc
48M     ./x86_64-softmmu/qemu-system-x86_64
48M     ./i386-softmmu/qemu-system-i386
43M     ./xtensa-softmmu/qemu-system-xtensa
43M     ./xtensaeb-softmmu/qemu-system-xtensaeb
42M     ./riscv64-softmmu/qemu-system-riscv64
42M     ./riscv32-softmmu/qemu-system-riscv32
41M     ./sparc64-softmmu/qemu-system-sparc64
41M     ./hppa-softmmu/qemu-system-hppa
40M     ./sh4-softmmu/qemu-system-sh4
40M     ./sh4eb-softmmu/qemu-system-sh4eb
40M     ./alpha-softmmu/qemu-system-alpha
37M     ./s390x-softmmu/qemu-system-s390x
31M     ./tricore-softmmu/qemu-system-tricore
31M     ./sparc-softmmu/qemu-system-sparc
31M     ./m68k-softmmu/qemu-system-m68k
30M     ./unicore32-softmmu/qemu-system-unicore32
30M     ./rx-softmmu/qemu-system-rx
30M     ./or1k-softmmu/qemu-system-or1k
30M     ./microblaze-softmmu/qemu-system-microblaze
30M     ./microblazeel-softmmu/qemu-system-microblazeel
30M     ./lm32-softmmu/qemu-system-lm32
30M     ./cris-softmmu/qemu-system-cris
29M     ./nios2-softmmu/qemu-system-nios2
29M     ./moxie-softmmu/qemu-system-moxie

```

## Userspace qemu

```
 du -ah ./ | grep -v "/$" | sort -rh | grep linux-user/qemu
30M     ./mipsn32-linux-user/qemu-mipsn32
30M     ./mipsn32el-linux-user/qemu-mipsn32el
30M     ./mips-linux-user/qemu-mips
30M     ./mipsel-linux-user/qemu-mipsel
30M     ./mips64-linux-user/qemu-mips64
30M     ./mips64el-linux-user/qemu-mips64el
26M     ./aarch64-linux-user/qemu-aarch64
26M     ./aarch64_be-linux-user/qemu-aarch64_be
20M     ./ppc-linux-user/qemu-ppc
20M     ./ppc64-linux-user/qemu-ppc64
20M     ./ppc64le-linux-user/qemu-ppc64le
20M     ./ppc64abi32-linux-user/qemu-ppc64abi32
19M     ./arm-linux-user/qemu-arm
19M     ./armeb-linux-user/qemu-armeb
17M     ./xtensa-linux-user/qemu-xtensa
17M     ./xtensaeb-linux-user/qemu-xtensaeb
15M     ./x86_64-linux-user/qemu-x86_64
15M     ./s390x-linux-user/qemu-s390x
15M     ./m68k-linux-user/qemu-m68k
15M     ./i386-linux-user/qemu-i386
14M     ./sparc-linux-user/qemu-sparc
14M     ./sparc64-linux-user/qemu-sparc64
14M     ./sparc32plus-linux-user/qemu-sparc32plus
14M     ./riscv64-linux-user/qemu-riscv64
14M     ./hppa-linux-user/qemu-hppa
14M     ./cris-linux-user/qemu-cris
13M     ./tilegx-linux-user/qemu-tilegx
13M     ./sh4-linux-user/qemu-sh4
13M     ./sh4eb-linux-user/qemu-sh4eb
13M     ./riscv32-linux-user/qemu-riscv32
13M     ./or1k-linux-user/qemu-or1k
13M     ./nios2-linux-user/qemu-nios2
13M     ./microblaze-linux-user/qemu-microblaze
13M     ./microblazeel-linux-user/qemu-microblazeel
13M     ./alpha-linux-user/qemu-alpha

```