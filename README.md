## Hi, I'm Yuliang Xiao (ApolloMonasa) 👋

CS undergraduate at **Hangzhou Dianzi University (HDU)**, based in **Hangzhou, China**.  
Focused on **Database Kernels, Storage Engines, Operating Systems, and AI Data Infrastructure** in **Rust**, **C++**, and **Go**.

- 🔭 Currently contributing to cloud-native storage/query engines ([GreptimeDB](https://github.com/GreptimeTeam/greptimedb)) and Rust OS kernels ([Asterinas](https://github.com/asterinas/asterinas)).
- 💼 Open to **Database / Storage / OS / AI Infra** internships & open-source collaboration.
- 🌐 Blog: [apollomonasa.github.io](https://apollomonasa.github.io/) · 📫 Email: [apollomonasa@gmail.com](mailto:apollomonasa@gmail.com)

![Isometric Commit Calendar](metrics.plugin.isocalendar.fullyear.svg)

---

### 🛠️ Selected Systems Projects

- **[MindScrath/Focos](https://github.com/MindScrath/Focos)** `Rust` `no_std` `RISC-V`  
  A from-scratch Unix-like OS kernel (~54K LoC Rust) running Alpine's dynamic `gcc` / `make` / `vim` / `git` toolchain on QEMU and physical **StarFive VisionFive2** hardware. Built the safe-Rust unified VFS (`MountNamespace`, `MS_BIND`, POSIX DAC), read-write Ext4 & FAT32 with a shared write-through block cache, VisionFive2 `DwMshc` SD & `Uart16550` drivers, Linux differential contract test suites, and zero-`unsafe` HNSW storage acceleration.

- **[ApolloMonasa/HDB](https://github.com/ApolloMonasa/HDB)** `C++17`  
  **H**DU **D**ata**B**ase — an educational relational database kernel framework (inspired by CMU 15-445 BusTub) covering disk & buffer pool management, record layout, concurrent B+ tree (latch crabbing), SQL execution, 2PL, and MVCC, alongside an evolving DB+AI kernel prototype (`HangDB`).

- **[db-camp](https://github.com/db-camp)** `C++` `Rust`  
  Community infrastructure for the National College Computer System Capability Challenge (Database Track), co-maintaining [`rmdb-base`](https://github.com/db-camp/rmdb-base) (LSM-Tree storage engine framework) and [`TPCC-Tester`](https://github.com/db-camp/TPCC-Tester).

- **[ApolloMonasa/Stocker](https://github.com/ApolloMonasa/Stocker)** `Go` `TypeScript` `React`  
  Multi-factor quantitative research and Sharpe-optimal portfolio construction platform built on Go microservices.

---

### ⚙️ Technical Stack

| Area | Technologies & Domains |
| :--- | :--- |
| **Languages** | **Rust** (`std` & `no_std`), **C++** (C++17/20), **Go**, Python, C, SQL |
| **Storage & Databases** | LSM-Tree, B+ Tree, Buffer Pool, MVCC / 2PL, Parquet / Columnar Storage, HNSW Vector Indexing, Apache DataFusion, PostgreSQL / MySQL |
| **OS & Low-Level** | RISC-V Sv39 MM, VFS & Filesystems (Ext4, FAT32), Block Cache, VirtIO / Board Drivers, Linux ABI & LTP Differential Testing, AscendC |
| **Engineering & Web** | Linux, QEMU, Docker, CMake, Git, gRPC / Protobuf, React / TypeScript |
