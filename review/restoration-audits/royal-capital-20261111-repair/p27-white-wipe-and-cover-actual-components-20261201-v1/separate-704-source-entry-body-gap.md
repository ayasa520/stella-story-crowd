现成材料已补齐 Crusch22 的完整可见入场，无需新采集或修改 extractor。旧源 index：/home/rikka/Projects/stella/data/native_recovery/royal-capital-20261110/repair-20261111/episode13-scene-identities-20261121-v1/p27-ending/frame-index.json（400887 B，SHA256 366e2bf31188aa81f56eedf7d87178e9a4a2eeb81f1f54fc11795995ceb985c8）。其1048帧从704.000（原PTS11264000，TB1/16000）到738.900；原请求窗口[704,739.6]不是新的EOF证明。首60帧补足新706-tail之前的入场；重叠988个原PTS全部对应，但JPEG字节不同，不声称像素字节相等。

直接审核入口是旧源 contact-01.jpg 到 contact-07.jpg，连续frame1..280（704.000–713.300）；实际为 /home/rikka/Projects/stella/artifacts/stella-script-continuation-20261121/p27-saved-normal-fullrecording-material-rootfalse-20261201-v1/saved-p27-ending 的 contacts/0275.jpg、0300.jpg、0325.jpg，连续ordinal275..349。源280格、实际75格全部按序看过，另开源12张/实际6张原尺寸，共28次真实图像打开。旧index1048项与保留decode.log的showinfo n/PTS逐项一致；源首280和实际275..349文件哈希均重核。全部1048旧源帧仍在。

| 阶段 | 原源：旧frame／原PTS，TB1/16000 | S3 actual：ordinal／PTS，TB1/1000 |
|---|---|---|
| 入场前 |1–17：Felis21仍在；18/11273072开始退；22–23很暗|275–293为录制前黑，294/9800起森林；不能拿启动黑当原剧情等待|
| Crusch可见入场 |24/11276272可辨，28/11278400眼开、手低|300/10000极淡影，302/10067可辨；眼开、手低/腰部|
| 完整可见动作 |31/11280000白手上抬；33/11281072升向胸；36/11282672覆胸；38/11283728眼渐闭|完整300–321可见段中没有同样抬手覆胸过程，保持低臂/腰部姿态|
| 持稳到退场 |41/11285328闭眼微笑、白手胸前；持续到92/11312528；93/11313072白wipe起|314面板入、317完整台词，至321/10700仍眼开且低臂；322/10733演员已退|
| 到CG |230/11386128揭图；251/11397328全CG|本轮body/face比较到演员退场后的349；其后的已审核CG链复用原primary refs|

结论：S3记录的可见 body 和 face 演出均不匹配原源。这个判断来自完整可见入场→动作→持稳→退场，不是仅比较706定格。它不接受任何motion/face token，也不证明一定需要独立face层。实际完整台词后的hold很短，原片SPEED×5，不能据此拟合clip时长或归因于字段、播放器/时钟。新S5按root说明不改22 entry/hold，S3可作该组件参考；新run仍须按原有流程核对。

原材料hash、精确帧/PTS和打开记录见 refs.json。来源与观察已发送 /root/e5_body21_full_visual 供独立复核；没有读取其结论作为证据。未新增媒体/编解码、浏览器、网络、API、DSP或D/C写入。
