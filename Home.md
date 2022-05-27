论文提出了体素化广义迭代最近点（VGICP）算法，用于快速准确的三维点云配准。本文所提出的方法通过体素化扩展了广义迭代最近点（GICP）方法，以避免昂贵的最邻近搜索，同时保持其准确性。与通过点云位置计算体素分布的正态分布变换 (NDT) 相比，本文通过聚合体素中每个点的分布来估计体素分布。体素化方法使算法能够有效地并行处理优化，提出的算法可以在 CPU 上以 30 Hz 的频率运行，在 GPU 上以 120 Hz 的频率运行。通过在模拟和真实环境中的评估，本文确认所提出算法的准确性与 GICP 相当，但比现有方法快得多。这将使三维激光雷达的应用成为可能，因为其要求对激光雷达不同帧点云之间的相对位姿进行快速计算。

本文工作的主要贡献如下:
1、提出了一种多点分布聚合方法，从较少的点稳健地估计体素的分布。
2、提出了VGICP算法，该算法与GICP一样精确，但比现有方法快得多。

https://mp.weixin.qq.com/s?__biz=MzIxOTczOTM4NA==&mid=2247542620&idx=4&sn=3c0db1ef932e11d7fd7d4ad9d8b95c74&chksm=97d4c2cba0a34bddc6224081d70f061c36b2235aa987bbf61242443bdb6d29654b88a46fdf5e&mpshare=1&scene=1&srcid=0428GoppfbyclOfHKvcKuNRB&sharer_sharetime=1651143288687&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.6.6516&platform=win#rd