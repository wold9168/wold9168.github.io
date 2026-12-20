---
layout: post
title: "27考研初试结束，一道408计网题目之记录"
tags: [life, postgraduate-entrance, network, TCP]
author:
  - wold9168
math: false
mermaid: true
render_with_liquid: false
---

终于。在接连两日的折磨以后，我完成了2027研究生入学考试的初试部分。今年的考研实在折磨，非但数一可以称得上是十年以来最难卷，便是408也是人中豪杰。我考完以后翻阅《TCP/IP详解》卷一[^1]的时候才发现，TCP的四次挥手过程中，第三次挥手的ACK值为`x+1`时，第四次挥手的SEQ值可以是`x`（下图是该插图的一个Mermaid复制）。

[^1]: 《TCP/IP详解 卷一：协议》原书第二版 图13-1 《一个普通TCP连接的建立与终止》

```mermaid
sequenceDiagram
    participant C as Active Opener<br/>(Client)
    participant S as Passive Opener<br/>(Server)

    %% 第一阶段：连接建立
    rect rgb(235, 245, 255)
    Note over C,S: Connection Set-Up<br/>(Three-Way Handshake)
    C->>S: SYN, Seq = ISN(c), (options)
    S->>C: SYN + ACK, Seq = ISN(s), ACK = ISN(c) + 1, (options)
    C->>S: ACK, Seq = ISN(c) + 1, ACK = ISN(s) + 1, (options)
    end

    %% 第二阶段：数据传输（本例中无数据传输）
    rect rgb(240, 255, 240)
    Note over C,S: Data Transfer (Established)<br/>[No Data Transferred in This Example]
    end

    %% 第三阶段：连接关闭
    rect rgb(255, 240, 240)
    Note over C,S: Connection Close<br/>(Modified Three-Way Handshake)
    C->>S: FIN+ACK, Seq = K, ACK = L, (options)
    S->>C: ACK, Seq = L, ACK = K + 1, (options)
    S->>C: FIN + ACK, Seq = L, ACK = K + 1, (options)
    C->>S: ACK, Seq = K, ACK = L + 1, (options)
    end
```

本次考试中有一题计网选择题考核你这一点，第三次挥手时，对端发来的 `ack_seq` 乃是 5001，问第四次挥手发回的 TCP Header 之 `seq`；结合题目其他条件，`seq` 只可在 5000 和 7000 里二选一。我心想 `ack_seq` 是 5001 说明 5000 以及之前的数据都已经 ACK 了，并且我记得第二、三次挥手之间可以插入一些数据传输，于是选了 7000。哎——

我觉得今年我上岸有点悬了，太难了。英语我还搞得云里雾里……

我于是感到很愁苦。