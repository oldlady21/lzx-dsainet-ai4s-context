# DSAINet: An Efficient Dual-Scale Attentive Interaction Network for General EEG Decoding — 中文精读笔记

<a id="reading-top"></a>

[三篇导读](<../astra-20261223/README.md>) · **综合笔记** · [设计精读](<../astra-20261223/dsainet/DSAINet-paper-xray.md>) · [研究卡片](<../astra-20261223/dsainet/DSAINet-paper-card.md>) · [原文 PDF](<Ma 等 - 2026 - DSAINet An Efficient Dual-Scale Attentive Interaction Network for General EEG Decoding.pdf>) · [跨篇分析](<../astra-20261223/DBCONFORMER_CROSS_ANALYSIS.md>) · [离线阅读](<../astra-20261223/index.html#dsainet-note>)

> **[从共享输入出发](#reading-section-04)**　两条路径看见相同的起点。先分清支内选择和跨支传递，再回到十库结果。

| 阅读路线 | 跳到章节 |
|---|---|
| 先读背景 | [01 先读结论](#reading-section-01)　·　[02 三个概念](#reading-section-02)　·　[03 研究问题](#reading-section-03) |
| 再读方法 | [04 走完模型](#reading-section-04) |
| 回看证据 | [05 实验](#reading-section-05)　·　[06 四项边界](#reading-section-06)　·　[07 认识](#reading-section-07) |
| 回查来源 | [08 原始记录](#reading-section-08) |

> 文件名沿用本任务指定论文简称：`DSAINet-note.md`。综合日期：2026-10-15。
> 笔记已完成现有材料综合；完整阅读产物链仍为**部分完成**：既有 Reader 是带来源的精读摘要，不是全文双语对照。本文的方法与结论依据同版本完整 PDF 及已完成的 X-Ray；未提供独立附录或补充材料。以下教学示例均非论文实验数据。

<a id="reading-section-01"></a>

## 1. 一段话读懂

DSAINet 研究的是：面对不同 EEG 任务，能否复用同一套轻量网络结构，在每个数据集分别训练后，仍然很好地识别未参加训练的被试。

它先把原始脑电压缩成一串时空特征，再用小卷积核和大卷积核分别观察较短与较宽的时间上下文。随后，各分支先整理自身信息，再向另一分支查询有用内容，最后挑选重要的时间位置进行分类。

作者在十个公开数据集上报告了最高的表内 ACC 均值，并在 PhysioNet-MI 上报告约 77K 参数、73.67 MMACs 的复杂度。

这支持架构可复用和离线计算量较低，但没有证明一套权重能直接迁移到未见任务，也没有完成实时部署或尺度互补机制的验证。[PDF pp. 1–5、7–10，Tables III–IV、Fig. 5][pdf01]

<a id="reading-section-02"></a>

## 2. 先理解三个背景概念

**一个 trial 是一段多通道 EEG。** 例如 22 个电极各记录 1000 个时间点，就得到一个 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>22</mn><mo>×</mo><mn>1000</mn></mrow><annotation encoding="application/x-tex">22&#92;times1000</annotation></semantics></math> 的矩阵。分类网络的任务是根据整段信号给出一个类别。电极之间有空间关系，时间点之间有时间关系；网络需要把二者组织成适合分类的表示。

**Token 是编码后的时间位置。** 本文的 token 不是单个原始采样点，而是卷积和池化后得到的特征向量。每个向量已经混合了一定时间范围和多个电极的信息。后面的时间卷积及注意力都在这些 token 上操作。

**跨被试与跨任务是不同问题。** 跨被试测试是训练时不使用测试者的数据；架构跨任务复用则是换一种任务后还使用相同主体结构。本文同时关注这两件事，但各数据集分别训练，没有展示同一组训练权重直接处理十个数据集。[PDF pp. 1、3、6–7][pdf01]

为了避免术语来回变化，本文将 token 称为“词元”，self-attention 称为“自注意力”，cross-attention 称为“交叉注意力”。“细/粗尺度”始终指模型中的时间感受野差异，不直接对应某个脑电频段或脑区。

<a id="reading-section-03"></a>

## 3. 问题从哪里来：提取两种特征以后，还需要决定怎样使用它们

已有模型可以用多个卷积核提取不同范围的时间模式。作者认为，困难还在后面：如果两路独立提取，最后才拼起来，某一路形成表示时就无法利用另一路的信息；如果把时间建模、特征筛选和融合都交给深注意力网络，又可能增加参数与计算成本。[PDF pp. 1–3][pdf01]

DSAINet 的核心思路是把工作分开安排：卷积形成时间表征，自注意力整理各分支内部关系，交叉注意力负责分支之间的信息交换。这样做可能让浅层注意力就足够发挥作用。这里的“可能”很重要：这是根据论文结构和结果作出的解释，而不是作者实验过程的真实记录，更不是已经排除了其他原因的机制结论。

作者也付出了代价。为保留共同骨干，模型没有显式使用电极拓扑、解剖结构或频率先验。它追求的是在多种数据设置下都可使用的一套结构，不是证明每个任务都不需要专门先验。[PDF p. 12，Sec. VI][pdf12]

<a id="reading-section-04"></a>

## 4. 顺着模型走一遍

![DSAINet 完整架构](<assets/astra-ds-fig02.png>)

*原论文 Figure 2，PDF p. 4。读图顺序：共同编码 → 两个时间卷积分支 → 各分支内部自注意力 → 双向交叉注意力 → 加权聚合 → 分类。*　[放大原图](<assets/astra-ds-fig02.png>) · [PDF 第 4 页][pdf04]

### 4.1 共同编码：先把原始电极信号变成特征序列

输入记为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>X</mi><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>C</mi><mo>×</mo><mi>T</mi></mrow></msup></mrow><annotation encoding="application/x-tex">X&#92;in&#92;mathbb R^{C&#92;times T}</annotation></semantics></math>，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>C</mi></mrow><annotation encoding="application/x-tex">C</annotation></semantics></math> 是电极数，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi></mrow><annotation encoding="application/x-tex">T</annotation></semantics></math> 是时间采样点。时空编码器包含时间卷积、跨所有电极的深度空间卷积和两次池化，输出为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>F</mi><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><msub><mi>f</mi><mn>2</mn></msub><mo>×</mo><mn>1</mn><mo>×</mo><mi>N</mi></mrow></msup></mrow><annotation encoding="application/x-tex">F&#92;in&#92;mathbb R^{f&#95;2&#92;times1&#92;times N}</annotation></semantics></math>。其中 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>f</mi><mn>2</mn></msub></mrow><annotation encoding="application/x-tex">f&#95;2</annotation></semantics></math> 是特征通道数，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>N</mi></mrow><annotation encoding="application/x-tex">N</annotation></semantics></math> 是池化后的时间位置数。转置、投影、加入位置编码后，得到共同输入 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>Z</mi><mn>0</mn></msub><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>N</mi><mo>×</mo><mi>d</mi></mrow></msup></mrow><annotation encoding="application/x-tex">Z&#95;0&#92;in&#92;mathbb R^{N&#92;times d}</annotation></semantics></math>；论文设置 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>d</mi><mo>=</mo><mn>40</mn></mrow><annotation encoding="application/x-tex">d=40</annotation></semantics></math>。[PDF pp. 3、7，Eqs. 1–5][pdf03]

电极轴压缩到 1，不代表只剩一个空间特征。多个特征通道可以保存不同的空间投影。准确地说，两条后续分支共用同一组时空编码结果，并没有各自重新读取原始电极。

**教学示例，非论文实验数据。** 两个电极在某时刻输出 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>6</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(2,6)</annotation></semantics></math>，一个空间滤波器用权重 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0.25</mn><mo separator="true">,</mo><mn>0.75</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0.25,0.75)</annotation></semantics></math>，得到 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>0.25</mn><mo>×</mo><mn>2</mn><mo>+</mo><mn>0.75</mn><mo>×</mo><mn>6</mn><mo>=</mo><mn>5</mn></mrow><annotation encoding="application/x-tex">0.25&#92;times2+0.75&#92;times6=5</annotation></semantics></math>；另一个滤波器若用 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(1,-1)</annotation></semantics></math>，得到 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>−</mo><mn>4</mn></mrow><annotation encoding="application/x-tex">-4</annotation></semantics></math>。电极维虽然被合并，但不同滤波器仍能保留不同空间组合。

### 4.2 双尺度卷积：让相同输入接受不同时间范围的观察

细分支的两层核大小为 3、7，粗分支为 11、15。两支输入相同，输出也都是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>N</mi><mo>×</mo><mi>d</mi></mrow><annotation encoding="application/x-tex">N&#92;times d</annotation></semantics></math>；没有一支比另一支少一半词元。变化的是感受野，而不是采样率或序列长度。[PDF pp. 3–4、7，Eqs. 6–10][pdf03]

为了提高效率，每个块先做 depthwise temporal convolution，即每个特征通道独立沿时间卷积，再用分组逐点变换进行通道扩张和投影，并加入 GELU、批归一化。最终把学到的修正量加回原输入。

设 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msubsup><mi>H</mi><mi>b</mi><mrow><mo stretchy="false">(</mo><mi mathvariant="normal">ℓ</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo></mrow></msubsup><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>d</mi><mo>×</mo><mi>N</mi></mrow></msup></mrow><annotation encoding="application/x-tex">H&#95;b^{(&#92;ell-1)}&#92;in&#92;mathbb R^{d&#92;times N}</annotation></semantics></math> 是第 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>b</mi></mrow><annotation encoding="application/x-tex">b</annotation></semantics></math> 个分支上一层的输入，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msubsup><mover accent="true"><mi>H</mi><mo stretchy="true">&#126;</mo></mover><mi>b</mi><mrow><mo stretchy="false">(</mo><mi mathvariant="normal">ℓ</mi><mo stretchy="false">)</mo></mrow></msubsup></mrow><annotation encoding="application/x-tex">&#92;widetilde H&#95;b^{(&#92;ell)}</annotation></semantics></math> 是该块算出的同形状修正量，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msubsup><mi>α</mi><mi>b</mi><mrow><mo stretchy="false">(</mo><mi mathvariant="normal">ℓ</mi><mo stretchy="false">)</mo></mrow></msubsup></mrow><annotation encoding="application/x-tex">&#92;alpha&#95;b^{(&#92;ell)}</annotation></semantics></math> 为可学习标量，则

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msubsup><mi>H</mi><mi>b</mi><mrow><mo stretchy="false">(</mo><mi mathvariant="normal">ℓ</mi><mo stretchy="false">)</mo></mrow></msubsup><mo>=</mo><msubsup><mi>H</mi><mi>b</mi><mrow><mo stretchy="false">(</mo><mi mathvariant="normal">ℓ</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo></mrow></msubsup><mo>+</mo><msubsup><mi>α</mi><mi>b</mi><mrow><mo stretchy="false">(</mo><mi mathvariant="normal">ℓ</mi><mo stretchy="false">)</mo></mrow></msubsup><msubsup><mover accent="true"><mi>H</mi><mo stretchy="true">&#126;</mo></mover><mi>b</mi><mrow><mo stretchy="false">(</mo><mi mathvariant="normal">ℓ</mi><mo stretchy="false">)</mo></mrow></msubsup><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">H&#95;b^{(&#92;ell)}=H&#95;b^{(&#92;ell-1)}+&#92;alpha&#95;b^{(&#92;ell)}&#92;widetilde H&#95;b^{(&#92;ell)}.</annotation></semantics></math>

这个式子的用途是让模型学习“需要改多少”，而不是强制用新特征完全替换旧特征。[PDF p. 4，Eq. 8][pdf04]

**教学示例。** 某位置原值为 2，卷积块输出的修正量为 1.9，标量为 0.1，那么输出为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn><mo>+</mo><mn>0.1</mn><mo>×</mo><mn>1.9</mn><mo>=</mo><mn>2.19</mn></mrow><annotation encoding="application/x-tex">2+0.1&#92;times1.9=2.19</annotation></semantics></math>。标量若为零，这条新增修正就不会改变该层输入。这个例子仅解释残差式；卷积块内的完整 GELU 手算见 X-Ray 第四节。

更大的核允许观察更宽的上下文，但不强制学出更有用或更互补的特征。例如短核和长核都可能学得接近恒等变换。因而“结构上是双尺度”和“功能上互补”需要分开判断。

此外，kernel 作用在池化后的词元上。固定 kernel 并不等于固定多少毫秒的生理尺度，因为采样率、池化及前端卷积共同决定对应的原始时间范围。

### 4.3 自注意力：每个位置从本分支的其他位置读取内容

卷积形成两种表征后，自注意力分别处理两条分支。它根据内容相似性，决定当前位置应从同支的哪些位置接收信息。其后还有残差、LayerNorm 和前馈网络。它不只是给原特征乘一个重要性系数，而是把其他位置的信息混合进来。[PDF p. 4，Eqs. 11–12][pdf04]

解释这个过程需要三个量：query 表示当前位置要找什么，key 表示各候选位置如何被匹配，value 表示实际要传来的内容。对一个 attention head，若 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>Q</mi><mo separator="true">,</mo><mi>K</mi><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>N</mi><mo>×</mo><msub><mi>d</mi><mi>h</mi></msub></mrow></msup></mrow><annotation encoding="application/x-tex">Q,K&#92;in&#92;mathbb R^{N&#92;times d&#95;h}</annotation></semantics></math>、<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>V</mi><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>N</mi><mo>×</mo><msub><mi>d</mi><mi>v</mi></msub></mrow></msup></mrow><annotation encoding="application/x-tex">V&#92;in&#92;mathbb R^{N&#92;times d&#95;v}</annotation></semantics></math>，标准计算为

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>A</mi><mo>=</mo><msub><mrow><mi mathvariant="normal">softmax</mi><mo>⁡</mo></mrow><mrow><mi>r</mi><mi>o</mi><mi>w</mi></mrow></msub><mtext> ⁣</mtext><mrow><mo fence="true">(</mo><mfrac><mrow><mi>Q</mi><msup><mi>K</mi><mi mathvariant="normal">⊤</mi></msup></mrow><msqrt><msub><mi>d</mi><mi>h</mi></msub></msqrt></mfrac><mo fence="true">)</mo></mrow><mo separator="true">,</mo><mspace width="2em"/><mi>O</mi><mo>=</mo><mi>A</mi><mi>V</mi><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">A=&#92;operatorname{softmax}&#95;{row}&#92;!&#92;left(&#92;frac{QK^&#92;top}{&#92;sqrt{d&#95;h}}&#92;right),&#92;qquad O=AV.</annotation></semantics></math>

<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>A</mi><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>N</mi><mo>×</mo><mi>N</mi></mrow></msup></mrow><annotation encoding="application/x-tex">A&#92;in&#92;mathbb R^{N&#92;times N}</annotation></semantics></math> 的每行是一组和为 1 的接收权重，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>N</mi><mo>×</mo><msub><mi>d</mi><mi>v</mi></msub></mrow></msup></mrow><annotation encoding="application/x-tex">O&#92;in&#92;mathbb R^{N&#92;times d&#95;v}</annotation></semantics></math> 是接收结果。这里展开的是原文 MHA 所封装的标准注意力算子。

**教学示例。** 取一个 query，对两个位置算出的缩放后匹配分数为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mi>ln</mi><mo>⁡</mo><mn>3</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(&#92;ln3,0)</annotation></semantics></math>，softmax 得到 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>3</mn><mi mathvariant="normal">/</mi><mn>4</mn><mo separator="true">,</mo><mn>1</mn><mi mathvariant="normal">/</mi><mn>4</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(3/4,1/4)</annotation></semantics></math>。若两个 value 为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(2,0)</annotation></semantics></math>、<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>2</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0,2)</annotation></semantics></math>，接收结果就是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>0.75</mn><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo><mo>+</mo><mn>0.25</mn><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>2</mn><mo stretchy="false">)</mo><mo>=</mo><mo stretchy="false">(</mo><mn>1.5</mn><mo separator="true">,</mo><mn>0.5</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">0.75(2,0)+0.25(0,2)=(1.5,0.5)</annotation></semantics></math>。两者都参与了输出，只是贡献比例不同。

作者将这一模块称为“细化”。但自注意力本身也能建立长程依赖，所以这种分工是设计安排，不是数学上保证卷积与注意力绝不重叠的功能边界。

### 4.4 交叉注意力：一条分支决定从另一条分支取什么

自注意力的 Q、K、V 来自同一分支；交叉注意力把 Q 留在接收方，把 K、V 换成另一分支。细支更新可写成

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mover accent="true"><mi>Z</mi><mo stretchy="true">‾</mo></mover><mi>f</mi></msub><mo>=</mo><mi mathvariant="normal">LN</mi><mo>⁡</mo><mtext> ⁣</mtext><mrow><mo fence="true">(</mo><msub><mi>Z</mi><mi>f</mi></msub><mo>+</mo><msub><mi>β</mi><mn>1</mn></msub><mi mathvariant="normal">MHA</mi><mo>⁡</mo><mo stretchy="false">(</mo><msub><mi>Z</mi><mi>f</mi></msub><mo separator="true">,</mo><msub><mi>Z</mi><mi>c</mi></msub><mo separator="true">,</mo><msub><mi>Z</mi><mi>c</mi></msub><mo stretchy="false">)</mo><mo fence="true">)</mo></mrow><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">&#92;overline Z&#95;f=&#92;operatorname{LN}&#92;!&#92;left(Z&#95;f+&#92;beta&#95;1&#92;operatorname{MHA}(Z&#95;f,Z&#95;c,Z&#95;c)&#92;right).</annotation></semantics></math>

<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>Z</mi><mi>f</mi></msub><mo separator="true">,</mo><msub><mi>Z</mi><mi>c</mi></msub><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>N</mi><mo>×</mo><mi>d</mi></mrow></msup></mrow><annotation encoding="application/x-tex">Z&#95;f,Z&#95;c&#92;in&#92;mathbb R^{N&#92;times d}</annotation></semantics></math> 是已经细化的细/粗表征，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>β</mi><mn>1</mn></msub></mrow><annotation encoding="application/x-tex">&#92;beta&#95;1</annotation></semantics></math> 是可学习标量，LN 为逐词元 LayerNorm。随后还有 FFN、残差和第二次 LN。粗支反向查询细支，使用另一个标量 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>β</mi><mn>2</mn></msub></mrow><annotation encoding="application/x-tex">&#92;beta&#95;2</annotation></semantics></math>。[PDF pp. 4–5，Eqs. 13–16][pdf04]

**接续教学示例。** 现在把上面的 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>1.5</mn><mo separator="true">,</mo><mn>0.5</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(1.5,0.5)</annotation></semantics></math> 理解为从粗支收到的消息。细支当前词元是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0,1)</annotation></semantics></math>，取 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>β</mi><mn>1</mn></msub><mo>=</mo><mn>0.5</mn></mrow><annotation encoding="application/x-tex">&#92;beta&#95;1=0.5</annotation></semantics></math>，残差结果为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0.75</mn><mo separator="true">,</mo><mn>1.25</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0.75,1.25)</annotation></semantics></math>。其均值为 1、标准差为 0.25；在忽略稳定项、LN 仿射参数取 1 和 0 的教学条件下，归一化后为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mo>−</mo><mn>1</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(-1,1)</annotation></semantics></math>。若示例 FFN 输出取零，后续残差与第二次 LN 仍得到 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mo>−</mo><mn>1</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(-1,1)</annotation></semantics></math>。

结构“双向”不等于两个方向传同样的内容或同样重要。实际效果还依赖 value、输出投影和 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>β</mi></mrow><annotation encoding="application/x-tex">&#92;beta</annotation></semantics></math>。尤其要注意：将 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>β</mi></mrow><annotation encoding="application/x-tex">&#92;beta</annotation></semantics></math> 设为零只关掉消息项，不能自动等同于删除整个模块，因为 LN 和 FFN 仍然存在。

### 4.5 聚合：最后决定哪些词元值得进入分类向量

每支需要从 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>N</mi></mrow><annotation encoding="application/x-tex">N</annotation></semantics></math> 个词元变成一个向量。模型用共享的可学习向量 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>q</mi><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mi>d</mi></msup></mrow><annotation encoding="application/x-tex">q&#92;in&#92;mathbb R^d</annotation></semantics></math> 给词元打分：

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>w</mi><mrow><mi>b</mi><mo separator="true">,</mo><mi>n</mi></mrow></msub><mo>=</mo><mfrac><mrow><mi>exp</mi><mo>⁡</mo><mo stretchy="false">(</mo><msup><mi>q</mi><mi mathvariant="normal">⊤</mi></msup><msub><mi>z</mi><mrow><mi>b</mi><mo separator="true">,</mo><mi>n</mi></mrow></msub><mo stretchy="false">)</mo></mrow><mrow><munderover><mo>∑</mo><mrow><mi>j</mi><mo>=</mo><mn>1</mn></mrow><mi>N</mi></munderover><mi>exp</mi><mo>⁡</mo><mo stretchy="false">(</mo><msup><mi>q</mi><mi mathvariant="normal">⊤</mi></msup><msub><mi>z</mi><mrow><mi>b</mi><mo separator="true">,</mo><mi>j</mi></mrow></msub><mo stretchy="false">)</mo></mrow></mfrac><mo separator="true">,</mo><mspace width="2em"/><msub><mi>p</mi><mi>b</mi></msub><mo>=</mo><munderover><mo>∑</mo><mrow><mi>n</mi><mo>=</mo><mn>1</mn></mrow><mi>N</mi></munderover><msub><mi>w</mi><mrow><mi>b</mi><mo separator="true">,</mo><mi>n</mi></mrow></msub><msub><mi>z</mi><mrow><mi>b</mi><mo separator="true">,</mo><mi>n</mi></mrow></msub><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">w&#95;{b,n}=&#92;frac{&#92;exp(q^&#92;top z&#95;{b,n})}{&#92;sum&#95;{j=1}^{N}&#92;exp(q^&#92;top z&#95;{b,j})},&#92;qquad p&#95;b=&#92;sum&#95;{n=1}^{N}w&#95;{b,n}z&#95;{b,n}.</annotation></semantics></math>

<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>z</mi><mrow><mi>b</mi><mo separator="true">,</mo><mi>n</mi></mrow></msub><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mi>d</mi></msup></mrow><annotation encoding="application/x-tex">z&#95;{b,n}&#92;in&#92;mathbb R^d</annotation></semantics></math> 是交互后的词元，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>w</mi><mrow><mi>b</mi><mo separator="true">,</mo><mi>n</mi></mrow></msub></mrow><annotation encoding="application/x-tex">w&#95;{b,n}</annotation></semantics></math> 是标量，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>p</mi><mi>b</mi></msub><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mi>d</mi></msup></mrow><annotation encoding="application/x-tex">p&#95;b&#92;in&#92;mathbb R^d</annotation></semantics></math> 是分支的整段表示。共享 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>q</mi></mrow><annotation encoding="application/x-tex">q</annotation></semantics></math> 意味着使用相同评分方式，但内容不同，权重仍然可以不同。[PDF p. 5，Eqs. 17–18][pdf05]

**教学示例。** 取 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>q</mi><mo>=</mo><mo stretchy="false">(</mo><mi>ln</mi><mo>⁡</mo><mn>3</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">q=(&#92;ln3,0)</annotation></semantics></math>。细支有两个词元 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(1,0)</annotation></semantics></math>、<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>2</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0,2)</annotation></semantics></math>，评分为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mi>ln</mi><mo>⁡</mo><mn>3</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(&#92;ln3,0)</annotation></semantics></math>，权重为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0.75</mn><mo separator="true">,</mo><mn>0.25</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0.75,0.25)</annotation></semantics></math>，得到 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>p</mi><mi>f</mi></msub><mo>=</mo><mo stretchy="false">(</mo><mn>0.75</mn><mo separator="true">,</mo><mn>0.5</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">p&#95;f=(0.75,0.5)</annotation></semantics></math>。粗支若有 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0,1)</annotation></semantics></math>、<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(1,1)</annotation></semantics></math>，权重变成 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0.25</mn><mo separator="true">,</mo><mn>0.75</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0.25,0.75)</annotation></semantics></math>，得到 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>p</mi><mi>c</mi></msub><mo>=</mo><mo stretchy="false">(</mo><mn>0.75</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">p&#95;c=(0.75,1)</annotation></semantics></math>。

最后拼接两支表示并线性分类：

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mover accent="true"><mi>y</mi><mo stretchy="true">^</mo></mover><mo>=</mo><msub><mi>W</mi><mrow><mi>c</mi><mi>l</mi><mi>s</mi></mrow></msub><mo stretchy="false">&#91;</mo><msub><mi>p</mi><mi>f</mi></msub><mi mathvariant="normal">∥</mi><msub><mi>p</mi><mi>c</mi></msub><mo stretchy="false">&#93;</mo><mo>+</mo><msub><mi>b</mi><mrow><mi>c</mi><mi>l</mi><mi>s</mi></mrow></msub><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">&#92;widehat y=W&#95;{cls}&#91;p&#95;f&#92;Vert p&#95;c&#93;+b&#95;{cls}.</annotation></semantics></math>

对 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>K</mi></mrow><annotation encoding="application/x-tex">K</annotation></semantics></math> 类问题，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>W</mi><mrow><mi>c</mi><mi>l</mi><mi>s</mi></mrow></msub><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>K</mi><mo>×</mo><mn>2</mn><mi>d</mi></mrow></msup></mrow><annotation encoding="application/x-tex">W&#95;{cls}&#92;in&#92;mathbb R^{K&#92;times2d}</annotation></semantics></math>，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>b</mi><mrow><mi>c</mi><mi>l</mi><mi>s</mi></mrow></msub><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mi>K</mi></msup></mrow><annotation encoding="application/x-tex">b&#95;{cls}&#92;in&#92;mathbb R^K</annotation></semantics></math>，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mover accent="true"><mi>y</mi><mo stretchy="true">^</mo></mover></mrow><annotation encoding="application/x-tex">&#92;widehat y</annotation></semantics></math> 是 logits。[PDF p. 5，Eq. 19][pdf05]

接上例，拼接结果为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0.75</mn><mo separator="true">,</mo><mn>0.5</mn><mo separator="true">,</mo><mn>0.75</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0.75,0.5,0.75,1)</annotation></semantics></math>。若二分类矩阵两行为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>0</mn><mo separator="true">,</mo><mn>1</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(1,0,1,0)</annotation></semantics></math>、<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>1</mn><mo separator="true">,</mo><mn>0</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0,1,0,1)</annotation></semantics></math>，偏置为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0.2</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0.2,0)</annotation></semantics></math>，得到 logits <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>1.7</mn><mo separator="true">,</mo><mn>1.5</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(1.7,1.5)</annotation></semantics></math>。softmax 后第一类概率约 0.5498，因此预测第一类。到这里，一段输入如何变成最终类别就闭合了。

当 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>q</mi><mo>=</mo><mn>0</mn></mrow><annotation encoding="application/x-tex">q=0</annotation></semantics></math> 时，所有权重都变成 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn><mi mathvariant="normal">/</mi><mi>N</mi></mrow><annotation encoding="application/x-tex">1/N</annotation></semantics></math>，该模块退化为均值池化。自适应聚合的价值是允许模型偏重某些时间位置；池化后分类头只面对 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn><mi>d</mi></mrow><annotation encoding="application/x-tex">2d</annotation></semantics></math> 个数，也避免把全部词元展平形成很宽的线性层。

[回到导航 ↑](#reading-top)

<a id="reading-section-05"></a>

## 5. 实验分别回答了什么

### 5.1 同一结构能否用于多种数据设置

作者使用五个 MI 数据集，以及抑郁、神经退行性疾病、心理负荷和认知注意相关数据，共十个数据集。固定的是主要架构超参数；batch size、学习率、训练轮数、预处理和评估协议按数据集改变。[PDF pp. 5–7，Tables I–II][pdf05]

例如嵌入宽度为 40、attention heads 为 4、dropout 为 0.25；但 batch size 为 32 或 128，学习率为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mn>10</mn><mrow><mo>−</mo><mn>3</mn></mrow></msup></mrow><annotation encoding="application/x-tex">10^{-3}</annotation></semantics></math> 或 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mn>10</mn><mrow><mo>−</mo><mn>4</mn></mrow></msup></mrow><annotation encoding="application/x-tex">10^{-4}</annotation></semantics></math>，epochs 为 30 或 100。

Shin2018 使用 100 epochs，因此不能把“非 MI 任务全部训练 30 epochs”当作论文设置。

下表给出主表 ACC 均值及与表内第二名的差值。单位为百分数，差值为百分点。[PDF p. 8，Tables III–IV；差值为算术整理][pdf08]

| 数据集 | DSAINet ACC | 表内第二名 | 领先幅度 |
|---|---:|---:|---:|
| BCIC-IV-2a | 61.79 | CTNet 60.08 | 1.71 |
| BCIC-IV-2b | 76.41 | DBConformer 76.37 | 0.04 |
| Zhou2016 | 78.21 | DBConformer 76.69 | 1.52 |
| OpenBMI | 82.89 | Deformer 81.99 | 0.90 |
| PhysioNet-MI | 63.90 | Deformer 63.38 | 0.52 |
| Mumtaz2017 | 89.33 | Conformer 87.79 | 1.54 |
| ADFTD | 59.65 | Deformer 57.74 | 1.91 |
| Rockhill2021 | 75.85 | CTNet 74.19 | 1.66 |
| EEGMat | 72.83 | Deformer 72.53 | 0.30 |
| Shin2018 | 84.81 | Deformer 82.35 | 2.46 |

跨十个数据集的最高均值支持整体竞争力，但优势大小并不一致。2b 仅领先 0.04 个百分点，weighted F1 与 DBConformer 同为 75.91%。另外，两张表各列 11 种基线，联合覆盖 13 种；不是每个数据集都完成了全部 13 种比较。

### 5.2 模块是否真的有帮助

完整模型在 2a、2b、ADFTD 的 ACC 分别为 61.79、76.41、59.65。删减后的均值下降如下。[PDF p. 8，Table V；单位：百分点][pdf08]

| 删减 | 2a | 2b | ADFTD |
|---|---:|---:|---:|
| 去位置编码 | 2.03 | 0.70 | 2.59 |
| 只保留细支 | 1.97 | 0.47 | 1.08 |
| 只保留粗支 | 1.60 | 0.67 | 1.81 |
| 去分支内注意力 | 1.72 | 0.92 | 0.68 |
| 去分支间注意力 | 1.65 | 0.85 | 2.00 |
| 用均值池化替代自适应聚合 | 1.97 | 0.83 | 2.73 |

这说明多个模块对所报告的均值有贡献，并且贡献随任务变化。例如 ADFTD 上聚合方式的影响比删除分支内注意力更大。不能仅因交互模块名字最醒目，就把所有收益都归给它。

单分支消融同时改变了容量；论文没有给等参数的加宽单支或双同尺度分支对照，因此还不能确定双支优势究竟有多少来自不同尺度。共享 tokenizer 也没有被整体单独替换验证。

Table V 另有 `w/o Attentive Interaction`，2a/2b/ADFTD 分别下降 2.43/0.51/2.03 个百分点。正文将其描述为末端融合，但又单列 `w/o Inter-Branch Attn.`。两者究竟保留了哪些子层，原文没有解释得足够清楚；不能自行把两行理解成同一个操作。

### 5.3 浅网络是否足够、计算量是否较低

![不同卷积与注意力深度的结果](<assets/astra-ds-fig03.png>)

*原论文 Figure 3，PDF p. 9。横轴分别为时间卷积块数和注意力层数，纵轴为 ACC/F1。*　[放大原图](<assets/astra-ds-fig03.png>) · [PDF 第 9 页][pdf09]

两层时间卷积、一层注意力在四个代表数据集上总体较好，继续加深通常收益有限。这为紧凑配置提供了经验依据，但没有排除数据量、优化或正则化对曲线的影响，也不是对所有超参数的完整搜索。[PDF pp. 9–10][pdf09]

效率部分报告 DSAINet 为 76.99K 参数、73.67 MMACs，Deformer 为 2.60M、586.92 MMACs。

按报告数值，前者 MACs 约为后者的八分之一。这是离线算子计数比较，不是八倍实际加速；运行延迟、显存和功耗需要实测。作者也明确把缺少部署评估列为局限。[PDF pp. 10、12][pdf10]

<a id="reading-section-06"></a>

## 6. 有四类边界，引用时必须一起带上

### 6.1 LOSO 的训练和验证并非完全被试互斥

原文 p. 6 先概括训练、验证、测试三者被试互斥，随后又写：2a、2b、Zhou2016 每轮留一名被试测试，从剩余每名被试的样本中取 20% 验证、80% 训练。依照具体步骤，训练和验证共享被试，测试者仍单独留出。

所以正确理解是“测试跨被试”，而不能不加限定地复述“三者被试互斥”。这处文字冲突不直接证明测试泄漏。其他数据集采用 subject-level k-fold，一折测试、一折验证、其余训练，文字描述则支持三者被试分离。[PDF pp. 6–7][pdf06]

### 6.2 效率段把与 F1 相同的数字写成了 ACC

Table III 中，PhysioNet-MI 上 DSAINet 的 ACC/F1 为 63.90/63.87，Deformer 为 63.38/63.37。但 p. 10 效率段将 63.87 和 63.37 称为 ACC，Fig. 5 纵轴也标 ACC。

本笔记保留这个不一致：主表 ACC 差为 0.52 个百分点，效率段引用的 0.50 恰好对应主表 F1 差值。它没有颠倒两者的均值排序，但影响指标的准确转述。旧 Reader 复述了效率段的写法，应结合这里的纠正阅读。

### 6.3 小标准差不自动代表所有被试都稳定领先

论文报告五个随机种子及 folds/LOSO runs 的 mean±std，但没有充分明确可重建的聚合顺序，也没有提供逐被试差值和成对统计检验。[PDF p. 7][pdf07]

一个教学例子能说明问题：两个 seeds 的被试成绩都是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>40</mn><mo separator="true">,</mo><mn>80</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(40,80)</annotation></semantics></math>，各 seed 平均分均为 60，于是 seed 平均分的标准差为零，但被试之间仍差 40 个百分点。必须知道 std 对什么单位计算，才能解释“稳定”。也不能仅凭两列均值和 std 判断统计显著性。

论文没有完整披露所有基线的调参预算、模型选择细节和版本；channel-wise z-score 的统计量拟合范围也不够明确。应把这些保留为复现信息缺口，既不能直接断言不公平或泄漏，也不能替原文假定这些问题全部已解决。

### 6.4 图像说明了关联，尚未证明脑机制

Fig. 6 展示八个数据集的九张平均 saliency 图，疾病图只包含相应患者组；它没有直接展示患者与健康组之间的归因差异。Fig. 7 展示的是词元之间的 attention，而不是电极连接。各子图色标范围不同，颜色不能直接跨图比较强弱。[PDF pp. 10–12][pdf10]

作者用这些图解释任务相关表征，这是合理的解释线索。但实际预测作用还依赖 value、残差强度等量，没有干预或随机化检验，不能把热图视作尺度互补或神经生理因果机制的证明。

<a id="reading-section-07"></a>

## 7. 真正值得带走的认识

这篇论文的可迁移价值，是把一条容易追踪的计算流程组织起来：先形成共同表示，再提供不同时间偏置，在分支内和分支间分别混合内容，最后把整段信息压成小向量。读懂这一流程，也就能分清一个模块改变的是输入表示、交互方式还是分类读出。

<a id="L227"></a>

对实验的另一条认识是：**不同结构、不同功能、功能互补、互补带来分类收益，是四层证据。** 不同 kernel 直接保证的主要是结构上的差异；Table V 支持删减后报告均值下降；它们之间仍缺少对功能、容量及消息作用的充分隔离。

待验证的启发可以围绕这些缺口展开，例如比较同等容量的同尺度双支、检查两个交互方向的独立作用、观察采样率变化后有效时间范围是否仍一致。这些只是从本文得到的理解问题，没有经过查新，也不是实验方案或已授权项目结论。Card 中的历史仓库诊断另有范围和时间约束，本笔记不把它们作为原论文证据。

<a id="reading-section-08"></a>

## 8. 来源、本轮复用与检查记录

> **版本说明**　下列记录属于原综合稿，表内卡片和精读链接保留当时版本。本次只整理展示，首读新稿见篇首。[排版前笔记](<history/20261223-2352-before-layout/DSAINet-note.md>)

### 论文身份

原文为 Zhiyuan Ma 等的 DSAINet，本地 PDF 共 13 页，标记 arXiv:2604.18095v1、2026-04-20；本次没有查证后续出版版本，不混用其他版本结果。本地 SHA-256 已重新核对为：

`c71585841480ba3d9697480d4d1d803a22a4efdb7db94250d175a72b8c90678f`

[原始 PDF](<Ma 等 - 2026 - DSAINet An Efficient Dual-Scale Attentive Interaction Network for General EEG Decoding.pdf>) 是事实依据。页码均指该 PDF 页序。没有提供另附的附录或 supplementary material，不能声称覆盖了未提供材料。

### 材料使用

| 阶段 | 文件 | 本轮状态 | 范围、核验及缺口 |
|---|---|---|---|
| Reader | [DSAINet-paper.md](DSAINet-paper.md) | partial；复用可定位部分 | 提供术语和原文锚点，但实际是证据摘要，不满足全文双语 Reader；S009 与效率段转述按本文第 6 节限定 |
| Card | [DSAINet-paper-card.md](DSAINet-paper-card.md) | reused | 复用 01–16 证据结构；原审计报告为 14/0/0，本轮未重跑；历史项目证据未移入论文结论 |
| X-Ray | [DSAINet-paper-xray.md](DSAINet-paper-xray.md) | reused | 覆盖完整 PDF 的设计逻辑、算例和证据边界；保留其对旧材料的纠正 |
| Note | [DSAINet-note.md](DSAINet-note.md) | generated | 新生成独立可读中文综合稿；完整中间产物链因 Reader 缺口仍标为部分完成 |

本轮依据现有产物完成综合，不重建全文双语翻译，不改写既有中间产物。方法、主要结果、消融和条件依据原文锚点核对；本轮再次直接回查 PDF p. 6 的 LOSO 与 p. 10 的效率数字冲突，并确认 PDF hash 与 X-Ray 一致。

[source_map.json](source_map.json) 可解析。[原审计报告](audit-report.json) 的图、表 inventory 均为 0，因此它的 pass 不能视作已自动核查全部图表；其审计结果仅按实际检查范围引用。文中图片及相对链接另作文件存在性检查，公式手算用教学设定与 X-Ray 对照。这些属于来源和格式核验，没有独立科学外审。

`wait-what-adapted: 中文重述、背景补全、术语核对；原 Skill 未被自动调用。` 根目录未发现 `GLOSSARY-MAP.md` 或 `GLOSSARY.md`，本轮沿用原文与 Reader 术语。重述时保留“表内均值”“部分设置”“未报告”等限定。

DeepXiv 因完整本地原文已具备而跳过；本轮未进行外部文献检索、查新或实验。保留的缺口包括全文双语 Reader、补充材料，以及原文未披露的统计聚合、部分消融实现和基线调参细节。

---

[论文底稿](<DSAINet-paper.md>) · [首读逐页记录](<../astra-20261223/dsainet/_work/READING.md>) · [排版前原稿](<history/20261223-2352-before-layout/DSAINet-note.md>) · [最初卡片](<DSAINet-paper-card.md>) · [最初精读](<DSAINet-paper-xray.md>) · [回到导航 ↑](#reading-top)

[pdf01]: <Ma 等 - 2026 - DSAINet An Efficient Dual-Scale Attentive Interaction Network for General EEG Decoding.pdf#page=1>
[pdf03]: <Ma 等 - 2026 - DSAINet An Efficient Dual-Scale Attentive Interaction Network for General EEG Decoding.pdf#page=3>
[pdf04]: <Ma 等 - 2026 - DSAINet An Efficient Dual-Scale Attentive Interaction Network for General EEG Decoding.pdf#page=4>
[pdf05]: <Ma 等 - 2026 - DSAINet An Efficient Dual-Scale Attentive Interaction Network for General EEG Decoding.pdf#page=5>
[pdf06]: <Ma 等 - 2026 - DSAINet An Efficient Dual-Scale Attentive Interaction Network for General EEG Decoding.pdf#page=6>
[pdf07]: <Ma 等 - 2026 - DSAINet An Efficient Dual-Scale Attentive Interaction Network for General EEG Decoding.pdf#page=7>
[pdf08]: <Ma 等 - 2026 - DSAINet An Efficient Dual-Scale Attentive Interaction Network for General EEG Decoding.pdf#page=8>
[pdf09]: <Ma 等 - 2026 - DSAINet An Efficient Dual-Scale Attentive Interaction Network for General EEG Decoding.pdf#page=9>
[pdf10]: <Ma 等 - 2026 - DSAINet An Efficient Dual-Scale Attentive Interaction Network for General EEG Decoding.pdf#page=10>
[pdf12]: <Ma 等 - 2026 - DSAINet An Efficient Dual-Scale Attentive Interaction Network for General EEG Decoding.pdf#page=12>
