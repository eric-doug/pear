<article data-v-997f8bc5="" class="event-manual-body"><section id="overview"><div class="manual-visual-showcase" aria-label="OpenLET 赛事视觉展示"><img class="manual-visual-banner" src="/media/openlet-manual-combined.png" alt="OpenLET 具身智能挑战赛主视觉"><img class="manual-visual-robot" src="/media/openlet-manual-robot.png" alt="OpenLET 赛事机器人"><p>OpenLET 具身智能挑战赛 · 仿真与真机持续评测</p></div>
  <h1 id="manual-section-1">赛事简介</h1>
  <p>本赛事支持代码分为基准代码（<a href="https://github.com/LejuRobotics/LeTools-Learning">LeTools-Learning</a> 仓库，分支：<code>main</code>）、仿真器（<a href="https://github.com/LejuRobotics/kuavo-ros-opensource">kuavo-ros-opensource</a> 仓库，分支：<code>opensource/openlet_embodied_ai_challenge_2026</code>）两大部分。功能一览如下：</p>
  <blockquote>
    <ul>
      <li>仿真器基于 MuJoCo，自带真实的机器人模型，以真实的物理学还原效果；</li>
      <li>支持 rosbag 到 LeRobot 的数据转换；</li>
      <li>IL 模型训练框架（DP、ACT）；</li>
      <li>模拟器部署接口以及自动、准确的评分系统；</li>
      <li>真机认证和部署接口。</li>
    </ul>
  </blockquote>

  <section>
    <h2 id="manual-section-2">参赛准备</h2>
    <p><strong>现在是冬季赛阶段：冬季只开放仿真赛；真机评测计划在春季赛开放。</strong></p>
    <ol>
      <li>
        <strong><a href="https://openlet.openatom.tech/events/openlet/register">赛事报名</a></strong>
        <div class="manual-prep-subitems">
          <p>队长进入赛事页面创建队伍，填写队伍和成员信息，然后将系统生成的邀请链接发送给队员；队员登录后打开链接并确认加入。所有成员确认后，由队长提交报名。</p>
          <p>报名后加入 QQ 讨论群 1003220737，群备注改为“团队名称-个人姓名”，以便收到赛事通知和技术答疑。</p>
        </div>
      </li>
      <li>
        <strong><a href="https://openlet.openatom.tech/events/openlet#manual-section-12">赛事数据</a></strong>
        <p>训练将用到的数据集详细信息</p>
      </li>
      <li>
        <strong><a href="https://openlet.openatom.tech/events/openlet#manual-section-10">安装训练指南</a></strong>
        <p>赛事基准代码的安装及使用方法</p>
      </li>
      <li>
        <strong><a href="https://openlet.openatom.tech/events/openlet#manual-section-11">提交说明</a></strong>
        <ol>
          <li>模型提交详细信息：仿真赛中，每个任务每天有 3 次有效提交次数，无效提交不计入提交次数。</li>
        </ol>
      </li>
    </ol>
  </section>

  <section id="season-ranking">
    <h2 id="manual-section-3">赛季与榜单</h2>
    <table class="docutils align-default">
      <thead>
        <tr>
          <th>赛季</th>
          <th>时间</th>
          <th>赛项</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>2026 冬季赛</td>
          <td>2026 年 9 月 29 日至 12 月 31 日</td>
          <td>仿真赛</td>
        </tr>
        <tr>
          <td>2027 春季赛</td>
          <td>2027 年 1 月 1 日至 3 月 31 日</td>
          <td>仿真赛、达到解锁条件后的真机赛</td>
        </tr>
      </tbody>
    </table>
    <p>每项任务满分 100 分。春季综合成绩按仿真 30%、真机 70% 折算为 100 分；冬季不以尚未开放的真机成绩计分。月榜、赛季榜分别结算，两个赛季的任务分数不直接相加。城市榜用于展示城市归属队伍的表现，城市汇总规则以正式公告为准。</p>
    <p>春季真机赛需先满足仿真解锁条件，具体分数线尚未公布。正式真机评测由官方主场执行，已完成调试的队伍无需到场练习也可按规则提交。</p>
  </section>

  <section id="tasks">
    <h2 id="manual-section-4">赛项任务</h2>
    <p>赛事设置三个工业场景任务，分别在仿真赛和真机赛阶段开放，具体开放时间以赛事通知为准。</p>

    <section>
      <h3 id="manual-section-5">任务一：零件取放拨杆</h3>
      <h4>任务目标</h4>
      <p>使用具身智能工具完成零件分类，并将拨杆拨至指定位置。</p>
      <div class="manual-task-scenes">
        <div class="manual-task-scene">
          <h4>真实场景</h4>
          <p>下图展示了该任务对应的工业现场参考：机器人在生产线附近对零件和料箱进行操作。</p>
          <figure class="align-default">
            <a class="reference internal image-reference" href="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/3c68b5582f3df0bfa1b660b59e790385.png">
              <img alt="零件取放拨杆任务的工业场景参考图" class="manual-task-real" src="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/3c68b5582f3df0bfa1b660b59e790385.png">
            </a>
            <figcaption>
              <p><span class="caption-text">工业场景参考图。</span></p>
            </figcaption>
          </figure>
        </div>
        <div class="manual-task-scene">
          <h4>仿真场景</h4>
          <p>下图展示了该任务对应的仿真比赛场景：机器人在工作台上抓取零件，并完成拨杆操作。</p>
          <figure class="align-default">
            <img alt="任务一仿真比赛场景" class="manual-task-simulation" src="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/5e1a6630e667f8a1979c0339b7bb54be.png">
            <figcaption>
              <p><span class="caption-text">仿真比赛场景。</span></p>
            </figcaption>
          </figure>
        </div>
      </div>
      <h4>评分要点</h4>
      <ul class="simple">
        <li><p><strong>场景与物件数量</strong>：零件 3 个，随机摆放于物料箱内；配置目标区域 1 处、拨杆 1 个及传送带 1 条。</p></li>
        <li><p><strong>动作完成度与得分</strong>：从箱中成功抓取1个零件得10分，共30分；将1个零件正确放置到目标区域得15分，共45分；完成拨杆操作，将物料箱送入传送带得25分。</p></li>
        <li><p><strong>双手协作方式</strong>：双手任务。</p></li>
        <li><p><strong>末端类型</strong>：黑漫灵巧手。</p></li>
        <li><p><strong>随机变化内容</strong>：场景光照变化；零件位置 ±10 cm；零件颜色变化；零件目标位置 ±10 cm 变化；拨杆位置 ±10 cm 变化。</p></li>
        <li><p><strong>超时扣分与终止规则</strong>：超时后每秒扣 0.5 分，超时扣分上限 10 分。</p></li>
      </ul>
    </section>

    <section>
      <h3 id="manual-section-6">任务二：双臂协同搬箱</h3>
      <h4>任务目标</h4>
      <p>使用双臂拆取不同高度的塑料箱，完成搬运并将其放入指定区域。</p>
      <div class="manual-task-scenes">
        <div class="manual-task-scene">
          <h4>真实场景</h4>
          <p>下图展示了该任务对应的工业现场参考：机器人使用双臂对不同位置和高度的料箱进行搬运。</p>
          <figure class="align-default">
            <a class="reference internal image-reference" href="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/2c2ab179a3d642e5b0e421d99c4f5674.png">
              <img alt="双臂协同搬箱任务的工业场景参考图" class="manual-task-real" src="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/2c2ab179a3d642e5b0e421d99c4f5674.png">
            </a>
            <figcaption>
              <p><span class="caption-text">工业场景参考图。</span></p>
            </figcaption>
          </figure>
        </div>
        <div class="manual-task-scene">
          <h4>仿真场景</h4>
          <p>下图展示了该任务对应的仿真比赛场景：机器人使用双臂搬运塑料箱，并将其放置到指定位置。</p>
          <figure class="align-default">
            <img alt="任务二仿真比赛场景" class="manual-task-simulation" src="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/4d809bd917cd0dd75c20739f77649d13.png">
            <figcaption>
              <p><span class="caption-text">仿真比赛场景。</span></p>
            </figcaption>
          </figure>
        </div>
      </div>
      <h4>评分要点</h4>
      <ul class="simple">
        <li><p><strong>场景与物件数量</strong>：塑料箱 2 个，初始桌面上放置 2 个塑料箱，位于机器人身前。</p></li>
        <li><p><strong>动作完成度与得分</strong>：机器人稳定抓取塑料箱得10分，共20分；搬运物料箱到目标位置，每个20分，共40分；将塑料箱放置到目标传送带上，每个15分，共30分；全部完成得奖励10分。</p></li>
        <li><p><strong>双手协作方式</strong>：双手分别抓取塑料箱左右两侧，协同完成抬升、搬运与放置。</p></li>
        <li><p><strong>末端类型</strong>：黑漫灵巧手。</p></li>
        <li><p><strong>随机变化内容</strong>：场景光照变化；塑料箱初始位置 ±10 cm；塑料箱颜色变化；目标位置 ±10 cm 变化。</p></li>
        <li><p><strong>超时扣分与终止规则</strong>：超时后每秒扣 1 分，超时扣分上限 20 分。</p></li>
      </ul>
    </section>

    <section>
      <h3 id="manual-section-7">任务三：小件循环上料</h3>
      <h4>任务目标</h4>
      <p>在规定物件范围内抓取不同形状的小件，并将其放入指定上料区域。</p>
      <div class="manual-task-scenes">
        <div class="manual-task-scene">
          <h4>真实场景</h4>
          <p>下图展示了该任务对应的工业现场参考：机器人从料框中抓取小件，并将其送入生产设备的上料位置。</p>
          <figure class="align-default">
            <a class="reference internal image-reference" href="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/6cc2bcb3e58224dc42c9a223172d26ab.png">
              <img alt="小件循环上料任务的工业场景参考图" class="manual-task-real" src="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/6cc2bcb3e58224dc42c9a223172d26ab.png">
            </a>
            <figcaption>
              <p><span class="caption-text">工业场景参考图。</span></p>
            </figcaption>
          </figure>
        </div>
        <div class="manual-task-scene">
          <h4>仿真场景</h4>
          <p>下图展示了该任务对应的仿真比赛场景：机器人循环抓取小件，并将其放入指定的上料区域。</p>
          <figure class="align-default">
            <img alt="任务三仿真比赛场景" class="manual-task-simulation" src="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/889171266eec9e03cfd4f57890f6424a.png">
            <figcaption>
              <p><span class="caption-text">仿真比赛场景。</span></p>
            </figcaption>
          </figure>
        </div>
      </div>
      <h4>评分要点</h4>
      <ul class="simple">
        <li><p><strong>场景与物件数量</strong>：小件 3 个，随机、非堆叠摆放于桌面上。</p></li>
        <li><p><strong>动作完成度与得分</strong>：机器人夹爪抓取小件得5分，共15分；移动到目标区域得15分，共45分；将1个小件放入目标区域得10分，共30分。全部完成得奖励10分。</p></li>
        <li><p><strong>动作流程</strong>：机器人用单手抓取桌面上的小件，移动到目标区域并放置，再返回桌面继续完成小件上料，直到桌面上的小件全部放置完毕。</p></li>
        <li><p><strong>双手协作方式</strong>：单手任务。</p></li>
        <li><p><strong>末端类型</strong>：黑漫灵巧手。</p></li>
        <li><p><strong>随机变化内容</strong>：场景光照变化；小件初始位置 ±10 cm；小件颜色变化；目标位置 ±10 cm 变化。</p></li>
        <li><p><strong>超时扣分与终止规则</strong>：超时后每秒扣 1 分，超时扣分上限 20 分。</p></li>
      </ul>
    </section>
  </section>
</section>

<section id="flow">
  <h1 id="manual-section-8">赛事流程</h1>

  <section id="registration">
    <h2 id="manual-section-9">赛事报名</h2>
    <h3>报名流程</h3>
    <ol>
      <li>
        <strong>登录平台</strong>
        <p>队长和队员先注册并登录 OpenLET 账号。</p>
      </li>
      <li>
        <strong>队长创建队伍</strong>
        <p>进入赛事页面，点击“队伍报名”，填写队伍信息、负责人信息，并填写队员的姓名和邮箱。队伍人数不能超过赛事上限。</p>
      </li>
      <li>
        <strong>发送邀请链接</strong>
        <p>队伍创建成功后，队长复制每位成员对应的邀请链接并发送给成员，队长本人也需要完成确认。</p>
      </li>
      <li>
        <strong>队员接受邀请</strong>
        <p>队员登录平台打开邀请链接，填写真实姓名、身份证号、成员身份、所属单位和手机号，并确认加入。登录邮箱不需要与邀请邮箱一致，但账号不能已经加入该赛事的其他队伍。</p>
      </li>
      <li>
        <strong>提交报名</strong>
        <p>所有成员确认加入后，队长在队伍页面点击“全部成员确认后提交报名”。队伍状态变为“报名审核中”，审核通过后报名正式完成。</p>
      </li>
      <li>
        <strong>提交评测</strong>
        <p>审核通过后，队长或任意已确认队员都可以提交评测作品。作品和成绩会自动归入该队伍。</p>
      </li>
      <li>
        <strong>调整成员</strong>
        <p>创建队伍后，队长可以继续邀请、替换成员或转交负责人，但总人数不能超过赛事上限。成员变更后，可能需要重新确认并提交审核。</p>
      </li>
    </ol>
    <p>每队 1—5 人。报名后核对队名和成员，同一赛季每人只加入一支队伍；同一单位可有多队，但成员不能重叠。正式提交前确认队伍信息，避免成绩与队伍归属不一致。报名是否成功，以赛事平台显示的队伍状态为准。</p>
  </section>

  <section id="installation">
    <h2 id="manual-section-10">安装训练指南</h2>
    <p>为确保比赛过程顺利，我们提供了数据下载、基准代码、仿真器环境等相关资源，供参赛者使用。请按以下步骤完成安装、配置与本地测试。</p>

    <section id="install-letools-learning">
      <h3 id="manual-section-11">1. 安装 LeTools-Learning（基准代码）仓库</h3>
      <p>此仓库用于数据转换、模型训练、模型部署。请使用 Git 获取最新的 <code>main</code> 分支代码：</p>
      <pre><code>git clone -b main --depth=1 https://github.com/LejuRobotics/LeTools-Learning</code></pre>
      <p>详细安装及使用步骤请参阅 GitHub 上的对应 <a href="https://github.com/LejuRobotics/LeTools-Learning/blob/main/README.md">README 文档</a>。</p>
    </section>

    <section id="install-kuavo-ros-opensource">
      <h3 id="manual-section-12">2. 安装 kuavo-ros-opensource（仿真器环境）仓库</h3>
      <p>此仓库用于运行仿真器。请使用 Git 获取最新的仿真器仓库 <code>opensource/openlet_embodied_ai_challenge_2026</code> 分支：</p>
      <pre><code>git clone -b opensource/openlet_embodied_ai_challenge_2026 --depth=1 https://github.com/LejuRobotics/kuavo-ros-opensource</code></pre>
            <h4>仿真环境 Docker 下载教程</h4>
      <p>文件已上传到阿里云 OSS，已核对远端文件大小并验证部分内容可以下载。</p>
      <ul>
        <li>文件名：<code>kuavo-runtime-delivery-clean-20260923.zip</code></li>
        <li>文件大小：2,506,217,789 字节，约 2.51 GB</li>
        <li>OSS 路径：<code>oss://leju-openlet/kuavo-runtime-delivery-clean-20260923.zip</code></li>
        <li>下载链接有效期：截至 <strong>2027 年 10 月 16 日 09:38:26（北京时间）</strong>。过期后需重新生成签名链接，文件仍保留在 OSS。</li>
      </ul>

      <h5>1. 下载文件</h5>
      <p><a href="https://leju-openlet.oss-cn-hangzhou.aliyuncs.com/kuavo-runtime-delivery-clean-20260923.zip?OSSAccessKeyId=LTAI5t5mG2XPvj4H95jiNJTK&amp;Expires=1823650706&amp;Signature=10DV50%2FQfa0Fb5cd9ynpO82FSKs%3D">点击下载 kuavo-runtime-delivery-clean-20260923.zip</a></p>
      <p>也可以在 Linux 或 macOS 终端运行以下命令，支持断点续传；网络中断后重新执行即可。请确保当前目录至少有 2.51 GB 可用空间。</p>
      <pre><code>curl --fail --location --retry 3 --continue-at - \
  --output kuavo-runtime-delivery-clean-20260923.zip \
  'https://leju-openlet.oss-cn-hangzhou.aliyuncs.com/kuavo-runtime-delivery-clean-20260923.zip?OSSAccessKeyId=LTAI5t5mG2XPvj4H95jiNJTK&amp;Expires=1823650706&amp;Signature=10DV50%2FQfa0Fb5cd9ynpO82FSKs%3D'
</code></pre>

      <h5>2. 验证文件完整性</h5>
      <p>Linux：</p>
      <pre><code>sha256sum kuavo-runtime-delivery-clean-20260923.zip
</code></pre>
      <p>macOS：</p>
      <pre><code>shasum -a 256 kuavo-runtime-delivery-clean-20260923.zip
</code></pre>
      <p>输出的 SHA-256 值应为：</p>
      <pre><code>e550d6858e26fcfbf4910fde79897a812ba5c7cce80c879a28091beda126c194
</code></pre>
      <p>一致表示下载文件与原始文件内容相同。下载无需配置 AccessKey；持有有效签名链接即可下载。</p>

      <section id="kuavo-docker-guide">
        <h4 id="manual-section-13">仿真环境 Docker 使用说明</h4>
        <p>本文说明如何在 Ubuntu 主机上安装 Docker、启用 NVIDIA GPU 容器支持、加载 Kuavo 环境镜像，以及使用项目仓库中的正式入口完成构建和运行。</p>
        <h5>1. 环境要求</h5>
        <h6>主机要求</h6>
        <ul>
<li>Linux amd64（x86_64）主机；</li>
<li>Ubuntu 22.04 或 Ubuntu 24.04；</li>
<li>NVIDIA GPU，且主机已安装可正常工作的 NVIDIA 驱动；</li>
<li>建议至少预留 30 GB 磁盘空间；</li>
<li>建议至少 16 GB 内存。正式配置使用 <code>-j2</code> 构建时，实测内存峰值约 7 GB。</li>
</ul>
        <h6>已验证的软件组合</h6>
        <table class="docutils align-default">
<thead><tr><th>项目</th><th>已验证版本</th></tr></thead>
<tbody>
<tr><td>主机系统</td><td>Ubuntu 24.04 amd64</td></tr>
<tr><td>Docker Engine</td><td>29.8.0</td></tr>
<tr><td>Docker Compose</td><td>5.5.1（项目入口不依赖 Compose）</td></tr>
<tr><td>NVIDIA Driver</td><td>595.91.07</td></tr>
<tr><td>NVIDIA Container Toolkit</td><td>1.20.0</td></tr>
<tr><td>容器系统</td><td>Ubuntu 20.04</td></tr>
<tr><td>ROS</td><td>Noetic</td></tr>
<tr><td>MuJoCo Python</td><td>3.2.3</td></tr>
</tbody>
</table>
        <p>Docker 和 NVIDIA Container Toolkit 不要求与表中版本号完全一致，但安装完成后必须通过本文的 Docker、GPU 和镜像检查。</p>
        <h5>2. 安装 Docker Engine</h5>
        <p>如果主机已经可以直接执行 <code>docker version</code>，跳到第 3 节。</p>
        <p>下面使用 Docker 官方 apt 仓库安装：</p>
        <pre><code>sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources &gt;/dev/null &lt;&lt;EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release &amp;&amp; echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker</code></pre>
        <p>将当前用户加入 <code>docker</code> 组，使项目脚本可以直接调用 Docker：</p>
        <pre><code>sudo usermod -aG docker "$USER"
newgrp docker</code></pre>
        <p><code>docker</code> 组拥有较高的主机权限。执行 <code>newgrp docker</code> 会进入一个新的 shell；也可以注销并重新登录后再继续。</p>
        <p>验证 Docker：</p>
        <pre><code>docker version
docker info</code></pre>
        <p>Docker 官方安装文档：<a href="https://docs.docker.com/engine/install/ubuntu/">https://docs.docker.com/engine/install/ubuntu/</a></p>
        <h5>3. 安装 NVIDIA Container Toolkit</h5>
        <p>先确认主机驱动工作正常：</p>
        <pre><code>nvidia-smi</code></pre>
        <p>如果该命令失败，应先安装或修复主机 NVIDIA 驱动，再继续配置容器 GPU。</p>
        <p>安装 NVIDIA Container Toolkit：</p>
        <pre><code>sudo apt-get update
sudo apt-get install -y --no-install-recommends ca-certificates curl gnupg2

curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
  sudo gpg --dearmor -o \
  /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L \
  https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list &gt;/dev/null

sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker</code></pre>
        <p>验证安装状态：</p>
        <pre><code>nvidia-ctk --version
docker info | grep -i runtime</code></pre>
        <p>NVIDIA 官方安装文档：<a href="https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html">https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html</a></p>
        <h5>4. 校验并加载环境镜像</h5>
        <p>交付目录包含：</p>
        <ul>
<li><code>kuavo-runtime-clean-0.6.1-gpu.tar.gz</code>：Docker 镜像归档；</li>
<li><code>SHA256SUMS</code>：镜像归档和 README 的校验值；</li>
<li><code>README.md</code>：本说明。</li>
</ul>
        <p>如果收到的是 ZIP 和对应的 <code>.sha256</code> 文件，先在二者所在目录执行：</p>
        <pre><code>sha256sum -c kuavo-runtime-delivery-clean-20260923.zip.sha256
unzip kuavo-runtime-delivery-clean-20260923.zip</code></pre>
        <p>然后进入解压后的交付目录：</p>
        <pre><code>cd kuavo-runtime-delivery-clean-20260923
sha256sum -c SHA256SUMS
docker load -i kuavo-runtime-clean-0.6.1-gpu.tar.gz</code></pre>
        <p>确认镜像已加载：</p>
        <pre><code>docker image inspect kuavo_opensource_mpc_wbc_img:0.6.1-gpu \
  --format 'id={{.Id}} size={{.Size}} workdir={{.Config.WorkingDir}}'</code></pre>
        <p>预期镜像 ID：</p>
        <pre><code>sha256:92d33a3a9863a6bf860326a06c4d2a26486d24b04233141d4464d850464c6262</code></pre>
        <p>检查镜像内的 ROS、MuJoCo 和 GPU：</p>
        <pre><code>docker run --rm --gpus all \
  --entrypoint bash \
  kuavo_opensource_mpc_wbc_img:0.6.1-gpu \
  -lc 'source /opt/ros/noetic/setup.bash &amp;&amp; \
       echo "ROS: $(rosversion -d)" &amp;&amp; \
       python3 -c "import mujoco; print(\"MuJoCo:\", mujoco.__version__)" &amp;&amp; \
       nvidia-smi --query-gpu=name,driver_version --format=csv,noheader'</code></pre>
        <p>该命令应输出 <code>ROS: noetic</code>、MuJoCo 版本和 NVIDIA GPU 信息。</p>
        <h5>5. 放置项目源码</h5>
        <p>推荐把源码放在宿主机的 <code>~/kuavo-workspace/kuavo-ros-opensource</code>。实际也可以选择其他有写权限且磁盘空间充足的位置。项目脚本会自动把当前 Git checkout 挂载到容器内固定路径 <code>/root/kuavo_ws</code>，因此不要手动把源码复制到镜像中。</p>
        <p>先将项目方提供的交付分支名填入 <code>DELIVERY_BRANCH</code>，再执行：</p>
        <pre><code>DELIVERY_BRANCH="opensource/openlet_embodied_ai_challenge_2026"
mkdir -p ~/kuavo-workspace
cd ~/kuavo-workspace
git clone --branch "$DELIVERY_BRANCH" --single-branch \
  https://github.com/LejuRobotics/kuavo-ros-opensource
cd kuavo-ros-opensource
git rev-parse HEAD</code></pre>
        <p>如果源码由项目方通过其他方式提供，直接进入包含 <code>run-scene1.sh</code>、<code>run-scene2.sh</code> 和 <code>run-scene3.sh</code> 的仓库根目录。</p>
        <h5>6. 创建容器并构建</h5>
        <p>以下命令都在宿主机的 <code>kuavo-ros-opensource</code> 仓库根目录执行。</p>
        <p>首次使用时创建容器：</p>
        <pre><code>./run-scene1.sh setup</code></pre>
        <p>该命令创建名为 <code>kuavo-mpc-wbc</code> 的持久容器，并把当前仓库挂载到容器内 <code>/root/kuavo_ws</code>。同一份源码后续不需要重复创建容器。</p>
        <p>从零构建 ROS 工作区：</p>
        <pre><code>./run-scene1.sh build  # 默认 -j8，首次编译约 10 分钟</code></pre>
        <pre><code>./run-scene1.sh build -j2  # 首次编译约 25 分钟</code></pre>
        <p>实际耗时取决于机器配置。编译大型 C++ 文件时可能连续数分钟没有新日志，只要命令未退出且主机仍有 CPU 占用，就让构建继续运行。成功时结尾应显示：</p>
        <pre><code>[build] Summary: All 62 packages succeeded!</code></pre>
        <p>源码发生需要重新编译的变化后，再次执行同一条 <code>build</code> 命令即可增量构建。</p>
        <h5>7. 启动模型入口</h5>
        <p>模型入口需要可用的 X11 桌面环境。先确认当前终端已设置显示地址：</p>
        <pre><code>echo "$DISPLAY"</code></pre>
        <p>为本次运行设置模型名称。该名称用于标识当前模型：</p>
        <pre><code>MODEL_NAME="team-model"</code></pre>
        <p>根据评测任务选择一个入口启动，每次只运行一个：</p>
        <pre><code>./run-scene1.sh model "$MODEL_NAME"
./run-scene2.sh model "$MODEL_NAME"
./run-scene3.sh model "$MODEL_NAME"</code></pre>
        <p>入口会启动对应任务的仿真环境、完成场景初始化并等待外部模型。模型推理程序应在另一个终端或进程中启动，并通过赛事规定的 ROS 接口与仿真环境通信。</p>
        <p>当终端出现模型仿真环境 ready 的日志后，再启动模型推理程序。保持模型入口所在终端运行；关闭该终端或按 <code>Ctrl+C</code> 会结束当前仿真流程。</p>
        <h6>task 与 collect 入口</h6>
        <p><code>task</code> 运行一次内置任务流程，显示仿真窗口，不录制 rosbag；可选参数为 seed，默认是 1；预置布局共 10 个，使用 1–10 选择。</p>
        <pre><code>./run-scene1.sh task
./run-scene1.sh task 3  # 选择第 3 个预置布局（1–10）</code></pre>
        <p><code>collect</code> 自动生成随机布局并运行指定轮数，无仿真窗口，录制 rosbag。以下命令采集 10 轮：</p>
        <pre><code>./run-scene1.sh collect 10</code></pre>
        <p>任务 2、3 分别换用 <code>run-scene2.sh</code>、<code>run-scene3.sh</code>，参数相同。每次只运行一个入口。</p>
        <h5>8. 查看状态与停止</h5>
        <p>查看容器和当前模型仿真进程：</p>
        <pre><code>./run-scene1.sh status</code></pre>
        <p>停止当前模型仿真相关进程，但保留容器和编译结果：</p>
        <pre><code>./run-scene1.sh stop</code></pre>
        <p>停止整个容器：</p>
        <pre><code>./scene1.sh container-stop</code></pre>
        <p>容器停止后，再次执行 <code>setup</code> 或任一需要容器的正式入口时会复用已有容器。</p>
        <h5>9. 常见问题</h5>
        <h6>Docker 权限错误</h6>
        <p>如果出现 <code>permission denied while trying to connect to the Docker daemon</code>：</p>
        <pre><code>sudo usermod -aG docker "$USER"
newgrp docker
docker info</code></pre>
        <h6>Docker 找不到 GPU</h6>
        <p>依次检查：</p>
        <pre><code>nvidia-smi
nvidia-ctk --version
docker info | grep -i runtime</code></pre>
        <p>然后重新执行第 4 节的镜像 GPU 检查。不要在容器内安装显卡驱动；驱动由宿主机提供，容器通过 NVIDIA Container Toolkit 使用它。</p>
        <h6>找不到镜像</h6>
        <p>如果 <code>setup</code> 报告找不到 <code>kuavo_opensource_mpc_wbc_img:0.6.1-gpu</code>，重新进入环境交付目录执行：</p>
        <pre><code>docker load -i kuavo-runtime-clean-0.6.1-gpu.tar.gz</code></pre>
        <h6>容器绑定了错误的源码目录</h6>
        <p>一个 <code>kuavo-mpc-wbc</code> 容器只绑定创建它时所在的仓库。如果移动了仓库，或需要运行另一份 checkout，请使用不同的容器名：</p>
        <pre><code>SCENE1_CONTAINER=kuavo-mpc-wbc-alt ./run-scene1.sh setup
SCENE1_CONTAINER=kuavo-mpc-wbc-alt ./run-scene1.sh build</code></pre>
      </section>
    </section>

    <section id="video-tutorial">
      <h3 id="manual-section-14">3. 视频教程</h3>
      <figure class="manual-video">
        <video preload="metadata" class="manual-video" controls="">
          <source src="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/1569aa07ae344a81885cdcb836060c71.mp4">
          您的浏览器不支持 HTML5 视频播放，请<a href="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/1569aa07ae344a81885cdcb836060c71.mp4">点击此处打开视频教程</a>。
        </video>
        <figcaption>安装与使用视频教程</figcaption>
      </figure>
    </section>

    <section id="local-model-inference-test">
      <h3 id="manual-section-15">4. 本地模型推理测试</h3>
      <p>请参考 <a href="https://github.com/LejuRobotics/LeTools-Learning">LeTools-Learning 仓库 main 分支的 README</a>，进行本地模型推理测试。</p>
    </section>
  </section>

  <section id="submit">
    <h2 id="manual-section-16">提交说明</h2>
    <p>在任务对应的提交入口上传当期规定的材料，选择正确赛项和队伍。提交后依次检查：上传完成、评测任务创建、评测成功、成绩归属正确、榜单可见。提交成功不等于评测成功；出现运行错误或零分时查看失败原因，再修复并重新提交。各任务可以分别迭代。</p>
    <p>模型提交详细信息：仿真赛中，每个任务每天有 3 次有效提交次数，无效提交不计入提交次数。</p>

    <section id="submit-simulation">
      <h3 id="manual-section-17">仿真赛代码提交与评测</h3>
      <p>将环境和代码打包为 Docker 镜像提交至比赛官网，评测结果和排行榜将在比赛官网公布。</p>

      <h4>注意事项</h4>
      <ul>
        <li>最终提交的文件为 zip 压缩包，里面包含两个文件：Docker 镜像 tar 文件、<code>run_with_gpu.sh</code>。</li>
        <li>请各位选手将 tar 文件和 zip 压缩包的名字定义为 <code>队伍/个人姓名_task{i}</code>。需要注意的是，<code>run_with_gpu.sh</code> 中需要将 <code>IMAGE_NAME</code> 和 <code>CONTAINER_NAME</code> 也改成对应的名字，以免无法运行。</li>
        <li>打包镜像前，一定要注意把 <code>deploy.yaml</code> 里的配置改好，测试回合数（<code>eval_episodes</code>）为 100 回合，最大回合步数（<code>max_episode_steps</code>）不超过 700（任务一）、650（任务二）、650（任务三）。</li>
        <li>提交时，一般情况使用提交结果入口即可正常提交。若文件过大导致上传失败（一般超过 5G 会出现这种情况），请稍后再进行尝试。</li>
        <li>提交前，请先确认好已经成功加入队伍（包括个人选手）。若提交并获得成绩后更改队伍或加入队伍，之前的成绩会作废。</li>
        <li>官方评测系统和本地仓库评测系统类似，各位选手提交前可以先在本地测试自己的模型性能，以便随时修改自己的代码。性能调试后再提交，以免过多浪费其他选手的评测资源。</li>
        <li>提交后，若评测成功，可以在天池竞赛提交页看到自己的分数；若评测失败，会显示评测失败并显示原因，此时请检查提交的文件是否正确。</li>
      </ul>

      <section id="submit-video-tutorial">
        <h4 id="manual-section-18">视频教程（下载打包过程可快进）</h4>
        <figure class="manual-video">
          <video preload="metadata" class="manual-video" controls="">
            <source src="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/83bba85e70753a421ba78f2079b6be4b.mp4">
            您的浏览器不支持 HTML5 视频播放，请<a href="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/83bba85e70753a421ba78f2079b6be4b.mp4">点击此处打开视频教程</a>。
          </video>
          <figcaption>提交与打包视频教程</figcaption>
        </figure>
      </section>
    </section>

    <section id="submit-real">
      <p class="manual-note"><strong>备注：</strong>如果提交或评测过程中遇到任何问题，请先查看 <a href="#manual-section-23">常见问题</a> 部分；若仍无法解决，请与我们的工作人员联系。</p>

      <section id="docker-acceleration">
        <h4 id="manual-section-19">配置 Docker 加速，打包环境</h4>

        <h5>1. 配置 Docker 镜像仓库镜像（可选）</h5>
        <p>从中国境内访问 Docker Hub 可能速度较慢。您可以使用镜像仓库，例如 DaoCloud 或其他公共加速器提供的镜像仓库。</p>
        <p>编辑 Docker 配置文件：</p>
        <pre><code>sudo vim /etc/docker/daemon.json</code></pre>
        <p>将其内容替换为以下内容：</p>
        <pre><code>{
  "default-runtime": "nvidia",
  "runtimes": {
    "nvidia": {
      "path": "nvidia-container-runtime",
      "args": []
    }
  },
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://docker.imgdb.de",
    "https://docker-0.unsee.tech",
    "https://docker.hlmirror.com",
    "https://docker.1ms.run",
    "https://func.ink",
    "https://lispy.org",
    "https://docker.xiaogenban1993.com"
  ]
}</code></pre>
        <p>保存文件并重启 Docker：</p>
        <pre><code>sudo systemctl daemon-reload
sudo systemctl restart docker
sudo systemctl status docker</code></pre>
      </section>

      <section id="conda-docker-pack">
        <h4 id="manual-section-20">Conda 与 Docker 打包核心流程</h4>
        <p>本流程使用普通安装，不使用 <code>pip install -e</code>，因此打包后不依赖选手机器上的源码绝对路径。</p>

        <h5>1. 填写路径</h5>
        <p>把下面路径替换成自己的实际路径：</p>
        <pre><code>export PROJECT_DIR="/home/zhangyutao/yuto/codes/work/LeTools-Learning" # "/填写/LeTools-Learning"
export SDK_REPO_DIR="/home/zhangyutao/yuto/codes/work/tmp/kuavo-ros-opensource" # "/填写/你的opensource或control仓库"
export LEROBOT_DIR="$PROJECT_DIR/third_party/lerobot"
export SOURCE_ENV="letools"       # 当前已经能运行项目的环境
export ENV_ARCHIVE="$PROJECT_DIR/myenv.tar.gz"</code></pre>
        <p>检查：</p>
        <pre><code>test -f "$PROJECT_DIR/setup.py"
test -f "$SDK_REPO_DIR/src/kuavo_humanoid_sdk/setup.py"
test -f "$LEROBOT_DIR/pyproject.toml"
test -d "$PROJECT_DIR/outputs"</code></pre>

        <h5>2. 创建打包环境</h5>
        <pre><code>conda activate "$SOURCE_ENV"
python -m pip install conda-pack</code></pre>
        <p>设置 SDK 版本：</p>
        <pre><code>export KUAVO_HUMANOID_SDK_VERSION="$(python -c "from importlib.metadata import version; print(version('kuavo_humanoid_sdk'))")"</code></pre>
        <p>如果上一步失败，就手动填写 SDK 源码对应的版本：</p>
        <pre><code>export KUAVO_HUMANOID_SDK_VERSION="填写SDK版本" # 1.4.4abc</code></pre>

        <h5>3. 普通安装本地包</h5>
        <p>不要加 <code>-e</code>：</p>
        <pre><code>python -m pip install --no-deps --no-build-isolation --force-reinstall \
  "$SDK_REPO_DIR/src/kuavo_humanoid_sdk"

python -m pip install --no-deps --no-build-isolation --force-reinstall \
  "$LEROBOT_DIR"

python -m pip install --no-deps --no-build-isolation --force-reinstall \
  "$PROJECT_DIR"</code></pre>
        <p>确认没有 editable 包：</p>
        <pre><code>python -m pip list --editable</code></pre>
        <p>上面命令不应列出任何包。然后加载 ROS 环境并测试。SDK 依赖 <code>geometry_msgs</code> 等 ROS 系统包，不能只运行 Conda Python：</p>
        <pre><code>source /opt/ros/noetic/setup.bash
python -c "from kuavo_humanoid_sdk import KuavoSDK, KuavoRobot, KuavoRobotState, DexterousHand; import lerobot; print('SDK and LeRobot OK')"</code></pre>
        <p>如果 SDK 使用 <code>kuavo_humanoid_sdk/msg</code> 下的 ROS 生成消息，再执行：</p>
        <pre><code>source /opt/ros/noetic/setup.bash
python - &lt;&lt;'PY'
import sysconfig
from pathlib import Path

site = Path(sysconfig.get_paths()["purelib"])
msg = site / "kuavo_humanoid_sdk" / "msg"
assert (msg / "kuavo_msgs/msg/_sensorsData.py").is_file()
(site / "kuavo_sdk_messages.pth").write_text("kuavo_humanoid_sdk/msg\n")
print("SDK message files OK")
PY

python -c "from kuavo_humanoid_sdk.msg.kuavo_msgs.msg import sensorsData; print('ROS messages OK')"</code></pre>

        <h5>4. 打包 Conda 环境</h5>
        <pre><code>conda-pack -n "$SOURCE_ENV" -o "$ENV_ARCHIVE"
ls -lh "$ENV_ARCHIVE"</code></pre>
        <p>这里不使用 <code>--ignore-editable-packages</code>，因为前一步已经确认没有 editable 包。</p>

        <h5>5. 准备 Docker 构建目录</h5>
        <p>构建目录应在项目目录之外：</p>
        <pre><code>export DOCKER_CONTEXT_DIR="/home/zhangyutao/yuto/codes/work/docker"  # "/填写/Docker构建目录"
mkdir -p "$DOCKER_CONTEXT_DIR/LeTools-Learning"

rsync -aL \
  --exclude='.git' \
  --exclude='/myenv/' \
  --exclude='/log/' \
  --exclude='/build/' \
  --exclude='/dist/' \
  --exclude='/*.tar' \
  --exclude='/*.tar.gz' \
  "$PROJECT_DIR/" "$DOCKER_CONTEXT_DIR/LeTools-Learning/"

cp "$ENV_ARCHIVE" "$DOCKER_CONTEXT_DIR/myenv.tar.gz"</code></pre>
        <p>目录结构：</p>
        <pre><code>Docker构建目录/
├── Dockerfile
├── .dockerignore
├── myenv.tar.gz
└── LeTools-Learning/
    ├── configs/
    ├── kuavo_deploy/
    ├── outputs/
    └── third_party/</code></pre>
        <p>SDK 已经在 Conda 环境包中，不需要再复制整个 <code>opensource/control</code> 仓库。</p>

        <h5>6. 修改模型路径</h5>
        <p>编辑构建副本中的配置：</p>
        <pre><code>nano "$DOCKER_CONTEXT_DIR/LeTools-Learning/configs/deploy/deploy.yaml"</code></pre>
        <p>把已有的 <code>pretrained_path</code> 改成相对于项目根目录的路径：</p>
        <pre><code>inference:
  policy_type: act
  pretrained_path: outputs/train/你的训练目录/checkpoints/你的步数/pretrained_model</code></pre>
        <p>不要填写打包机器上的绝对路径。容器内项目根目录固定为 <code>/root/letools-learning</code>。</p>

        <h5>7. 编写 Dockerfile</h5>
        <p>在 <code>$DOCKER_CONTEXT_DIR/Dockerfile</code> 中写入：</p>
        <pre><code>FROM ros:noetic-ros-core-focal AS builder
WORKDIR /root/letools-learning

COPY myenv.tar.gz /tmp/myenv.tar.gz
RUN mkdir -p myenv \
    &amp;&amp; tar -xzf /tmp/myenv.tar.gz -C myenv \
    &amp;&amp; /bin/bash -c 'source myenv/bin/activate &amp;&amp; conda-unpack'

FROM ros:noetic-ros-core-focal
ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get update &amp;&amp; apt-get install -y --no-install-recommends \
    ros-noetic-cv-bridge \
    ros-noetic-apriltag-ros \
    libportaudio2 \
    &amp;&amp; rm -rf /var/lib/apt/lists/*

WORKDIR /root/letools-learning
COPY --from=builder /root/letools-learning/myenv ./myenv
COPY LeTools-Learning/ .

ENV PATH="/root/letools-learning/myenv/bin:/opt/conda/bin:$PATH"
ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8
ENV ROS_MASTER_URI=http://127.0.0.1:11311
ENV ROS_IP=127.0.0.1
ENV PYTHONPATH="/root/letools-learning"

RUN printf '%s\n' \
    'source /opt/ros/noetic/setup.bash' \
    'source /root/letools-learning/myenv/bin/activate' \
    'export ROS_MASTER_URI=http://127.0.0.1:11311' \
    'export ROS_IP=127.0.0.1' \
    'export PYTHONPATH=/root/letools-learning:${PYTHONPATH}' \
    &gt; /etc/profile.d/letools.sh

# BASH_ENV also covers non-interactive `bash -c` and docker exec commands.
ENV BASH_ENV=/etc/profile.d/letools.sh

RUN /bin/bash -c 'source /opt/ros/noetic/setup.bash &amp;&amp; \
    source /root/letools-learning/myenv/bin/activate &amp;&amp; \
    cd /tmp &amp;&amp; \
    python -c "from kuavo_humanoid_sdk import KuavoSDK, KuavoRobot, KuavoRobotState, DexterousHand; import lerobot; print(\"SDK OK\")"'

CMD ["bash"]</code></pre>
        <p>此 Dockerfile 不安装 pip 包、不使用 editable 安装，也不复制 SDK 源码仓库；它直接使用已打包的 Conda 环境。</p>

        <h5>8. 编写 .dockerignore</h5>
        <p>在 <code>$DOCKER_CONTEXT_DIR/.dockerignore</code> 中写入：</p>
        <pre><code>**
!myenv.tar.gz
!LeTools-Learning/
!LeTools-Learning/**

LeTools-Learning/**/.git
LeTools-Learning/**/__pycache__
LeTools-Learning/myenv
LeTools-Learning/log
LeTools-Learning/build
LeTools-Learning/dist
LeTools-Learning/*.tar
LeTools-Learning/*.tar.gz</code></pre>
        <p>不要添加 <code>LeTools-Learning/outputs</code>，否则模型不会进入镜像。</p>

        <h5>9. 构建、导出和加载</h5>
        <pre><code>cd "$DOCKER_CONTEXT_DIR"
docker build -t letools_v0:latest .

# 检查环境、项目源码和平台配置
docker run --rm --gpus all --network host letools_v0:latest \
  bash -lc 'python - &lt;&lt;"PY"
import kuavo_humanoid_sdk
import lerobot
from kuavo_deploy.config import get_arm_joint_slice

print(kuavo_humanoid_sdk.__file__)
print(lerobot.__file__)
assert get_arm_joint_slice("5w")
print("platform config OK")
PY'

# 导出镜像
export IMAGE_TAR="$DOCKER_CONTEXT_DIR/letools_v0.tar" # "/填写/导出位置/letools_v0.tar"
docker save -o "$IMAGE_TAR" letools_v0:latest
ls -lh "$IMAGE_TAR"</code></pre>
        <p>另一台机器加载：</p>
        <pre><code>docker load -i "/填写/收到的文件位置/letools_v0.tar"</code></pre>

        <h5>10. 运行配置</h5>
        <p>确保宿主机已启动仿真器，并安装了 NVIDIA Container Toolkit：</p>
        <pre><code>docker run --rm -it --gpus all --network host letools_v0:latest</code></pre>
        <p>容器内执行：</p>
        <pre><code>cd /root/letools-learning
python kuavo_deploy/eval.py</code></pre>
        <p>选择配置 3。看到下面内容，说明环境、SDK 和模型已经加载：</p>
        <pre><code>Model loaded from /root/letools-learning/outputs/...
Model device: cuda</code></pre>
        <p>首次加载 ACT 模型时，torchvision 可能联网下载约 45 MB 的 ResNet18 权重；这是正常现象，需保证容器首次运行时可以联网。</p>
        <p>如果随后出现：</p>
        <pre><code>service [/simulator/reset] unavailable</code></pre>
        <p>说明 ROS 仿真服务没有启动或网络配置不正确，需要先启动仿真器；这不是打包失败。</p>
      </section>

      <section id="run-with-gpu">
        <h4 id="manual-section-21">使用 run_with_gpu.sh 启动镜像</h4>
        <p>把下面脚本保存为项目根目录的 <code>run_with_gpu.sh</code>，并确保 <code>letools_v0.tar</code> 与脚本在同一目录：</p>
        <pre><code>#!/usr/bin/env bash
set -Eeuo pipefail

IMAGE_NAME="letools_v0"
CONTAINER_NAME="letools_v0"
IMAGE_TAR="${IMAGE_NAME}.tar"

if [ "$(docker ps -aq -f name=${CONTAINER_NAME})" ]; then
    echo "Container exists. Removing..."
    docker rm -f "${CONTAINER_NAME}"
fi

EXISTING_IMAGE=$(docker images -q "$IMAGE_NAME")
if [ "$EXISTING_IMAGE" ]; then
    echo "Image $IMAGE_NAME already exists. Removing..."
    docker rmi -f "$IMAGE_NAME"
fi

if [ -f "$IMAGE_TAR" ]; then
    echo "Loading image from $IMAGE_TAR..."
    docker load -i "$IMAGE_TAR"
else
    echo "Error: $IMAGE_TAR not found!"
    exit 1
fi

DOCKER_COMMON_ARGS=(
    --gpus all
    --net=host
    -e ROS_MASTER_URI=http://127.0.0.1:11311
    -e ROS_IP=127.0.0.1
    --name "${CONTAINER_NAME}"
)

if [[ -t 0 &amp;&amp; -t 1 ]]; then
    docker run "${DOCKER_COMMON_ARGS[@]}" -it "${IMAGE_NAME}" bash
else
    # OpenLET/eval has no TTY; keep the container alive for docker exec.
    docker run -d "${DOCKER_COMMON_ARGS[@]}" "${IMAGE_NAME}" tail -f /dev/null
    echo "Container ${CONTAINER_NAME} started in background."
fi</code></pre>
        <p>运行：</p>
        <pre><code>cd "/填写/run_with_gpu.sh所在目录"
bash run_with_gpu.sh</code></pre>
        <p>如果 ROS master 在其他机器，请将脚本中的 <code>ROS_MASTER_URI</code> 改成实际地址，并确保容器可以访问该地址。</p>
        <p>按照赛事提交文件名要求重命名导出的镜像。跟正确的 <code>run_with_gpu.sh</code> 打包成一个高压缩率的压缩包，按照赛事要求，重命名压缩包后方可提交至比赛官网。评测结果和排行榜将在比赛官网公布。</p>
      </section>
    </section>
  </section>

  <section id="data" class="manual-data-mobile">
    <h2 id="manual-section-22">赛事数据</h2>
    <h4>rosbag 话题说明</h4>

    <h4><code>/cam_h/color/image_raw/compressed</code> 头部相机图像</h4>
    <ol>
      <li>功能描述：用于发布头部相机的压缩彩色图像数据。</li>
      <li>消息类型：<code>sensor_msgs/CompressedImage</code></li>
      <li>消息字段：
        <ul>
          <li>header (std_msgs/Header)：消息头</li>
          <li>format (string)：图像编码格式</li>
          <li>data (uint8[])：JPEG 压缩图像数据</li>
        </ul>
      </li>
    </ol>

    <h4><code>/cam_l/color/image_raw/compressed</code> 左侧相机图像</h4>
    <ol>
      <li>功能描述：用于发布左侧相机的压缩彩色图像数据。</li>
      <li>消息类型：<code>sensor_msgs/CompressedImage</code></li>
      <li>消息字段：
        <ul>
          <li>header (std_msgs/Header)：消息头</li>
          <li>format (string)：图像编码格式</li>
          <li>data (uint8[])：JPEG 压缩图像数据</li>
        </ul>
      </li>
    </ol>

    <h4><code>/cam_r/color/image_raw/compressed</code> 右侧相机图像</h4>
    <ol>
      <li>功能描述：用于发布右侧相机的压缩彩色图像数据。</li>
      <li>消息类型：<code>sensor_msgs/CompressedImage</code></li>
      <li>消息字段：
        <ul>
          <li>header (std_msgs/Header)：消息头</li>
          <li>format (string)：图像编码格式</li>
          <li>data (uint8[])：JPEG 压缩图像数据</li>
        </ul>
      </li>
    </ol>

    <h4><code>/joint_cmd</code> 关节控制指令</h4>
    <ol>
      <li>功能描述：用于发布机器人 20 个关节的位置、速度、力矩及控制参数。</li>
      <li>消息类型：<code>kuavo_msgs/jointCmd</code></li>
      <li>消息字段：
        <ul>
          <li>header (std_msgs/Header)：消息头</li>
          <li>joint_q (float64[])：关节位置</li>
          <li>joint_v (float64[])：关节速度</li>
          <li>tau (float64[])：关节力矩</li>
          <li>tau_max (float64[])：最大力矩</li>
          <li>tau_ratio (float64[])：力矩比例</li>
          <li>joint_kp (float64[])：位置控制增益</li>
          <li>joint_kd (float64[])：速度控制增益</li>
          <li>control_modes (int32[])：关节控制模式</li>
        </ul>
      </li>
    </ol>

    <h4><code>/kuavo_arm_traj_synced</code> 同步机械臂关节状态</h4>
    <ol>
      <li>功能描述：用于发布同步后的机械臂关节名称和位置数据。</li>
      <li>消息类型：<code>sensor_msgs/JointState</code></li>
      <li>消息字段：
        <ul>
          <li>header (std_msgs/Header)：消息头</li>
          <li>name (string[])：关节名称</li>
          <li>position (float64[])：关节位置</li>
          <li>velocity (float64[])：关节速度，本包为空</li>
          <li>effort (float64[])：关节力或力矩，本包为空</li>
        </ul>
      </li>
    </ol>

    <h4><code>/sensors_data_raw</code> 原始传感器数据</h4>
    <ol>
      <li>功能描述：用于发布机器人关节、IMU、末端执行器和力/力矩传感器数据。</li>
      <li>消息类型：<code>kuavo_msgs/sensorsData</code></li>
      <li>消息字段：
        <ul>
          <li>header (std_msgs/Header)：消息头</li>
          <li>sensor_time (time)：传感器时间</li>
          <li>joint_data (kuavo_msgs/jointData)：关节数据（joint_q、joint_v、joint_vd、joint_torque）</li>
          <li>imu_data (kuavo_msgs/imuData)：IMU 数据（gyro、acc、free_acc、quat）</li>
          <li>end_effector_data (kuavo_msgs/endEffectorData)：末端执行器数据</li>
          <li>FTsensor_data (kuavo_msgs/FTsensorData)：力/力矩传感器数据（Fx、Fy、Fz、Mx、My、Mz）</li>
        </ul>
      </li>
    </ol>

    <h4><code>/kuavo_arm_traj</code> 机械臂轨迹数据</h4>
    <ol>
      <li>功能描述：用于发布机械臂关节轨迹或位置目标。</li>
      <li>消息类型：<code>sensor_msgs/JointState</code></li>
      <li>消息字段：
        <ul>
          <li>header (std_msgs/Header)：消息头</li>
          <li>name (string[])：关节名称</li>
          <li>position (float64[])：关节位置</li>
          <li>velocity (float64[])：关节速度，本包为空</li>
          <li>effort (float64[])：关节力或力矩，本包为空</li>
        </ul>
      </li>
    </ol>

    <h4><code>/sg100_hand_state</code> 灵巧手状态</h4>
    <ol>
      <li>功能描述：用于发布 SG100 左右灵巧手的连接状态、错误码、关节位置、速度、电流和控制模式。</li>
      <li>消息类型：<code>kuavo_msgs/SG100HandState</code></li>
      <li>消息字段：
        <ul>
          <li>header (std_msgs/Header)：消息头</li>
          <li>left_hand_connected / right_hand_connected (bool)：左右手连接状态</li>
          <li>left_error_code / right_error_code (uint8)：左右手错误码</li>
          <li>left_hand_positions / velocities / currents (float32[])：左手位置、速度、电流</li>
          <li>right_hand_positions / velocities / currents (float32[])：右手位置、速度、电流</li>
          <li>left_hand_currents_d / left_hand_modes、right_hand_currents_d / right_hand_modes：期望电流和控制模式</li>
          <li>left_frame_count / right_frame_count (uint32)：左右手帧计数</li>
        </ul>
      </li>
    </ol>

    <h4><code>/sg100_hand_command</code> 灵巧手控制指令</h4>
    <ol>
      <li>功能描述：用于发布 SG100 左右灵巧手的位置、速度、控制模式和控制参数。</li>
      <li>消息类型：<code>kuavo_msgs/SG100HandCommand</code></li>
      <li>消息字段：
        <ul>
          <li>header (std_msgs/Header)：消息头</li>
          <li>control_mode (int8)：控制模式</li>
          <li>left_hand_positions / right_hand_positions (float32[])：左右手位置指令</li>
          <li>left_hand_velocities / right_hand_velocities (float32[])：左右手速度指令</li>
          <li>left_enable_mask / right_enable_mask (uint16)：左右手使能掩码</li>
          <li>left_hand_control_mode / right_hand_control_mode (int8[])：左右手关节控制模式</li>
          <li>left_hand_kp、right_hand_kp / left_hand_kd、right_hand_kd：位置和速度增益</li>
          <li>left_hand_torque_ff、right_hand_torque_ff：力矩前馈</li>
          <li>left_hand_output_limit、right_hand_output_limit：输出限制</li>
        </ul>
      </li>
    </ol>

    <h4><code>/cmd_vel</code> 移动底盘速度指令</h4>
    <ol>
      <li>功能描述：用于发布移动底盘的线速度和角速度。</li>
      <li>消息类型：<code>geometry_msgs/Twist</code></li>
      <li>消息字段：
        <ul>
          <li>linear (geometry_msgs/Vector3)：线速度（x 前后、y 左右、z 垂直）</li>
          <li>angular (geometry_msgs/Vector3)：角速度（x 绕 X、y 绕 Y、z 绕 Z）</li>
        </ul>
      </li>
    </ol>

    <h4><code>/tf</code> 动态坐标变换</h4>
    <ol>
      <li>功能描述：用于发布机器人运行过程中的动态坐标系变换关系。</li>
      <li>消息类型：<code>tf2_msgs/TFMessage</code></li>
      <li>消息字段：
        <ul>
          <li>transforms (geometry_msgs/TransformStamped[])：坐标变换数组（header、child_frame_id、transform）</li>
        </ul>
      </li>
    </ol>

    <h4><code>/tf_static</code> 静态坐标变换</h4>
    <ol>
      <li>功能描述：用于发布机器人、相机、灵巧手、雷达和末端执行器之间的静态坐标变换关系。</li>
      <li>消息类型：<code>tf2_msgs/TFMessage</code></li>
      <li>消息字段：
        <ul>
          <li>transforms (geometry_msgs/TransformStamped[])：静态坐标变换数组（header、child_frame_id、transform.translation、transform.rotation）</li>
        </ul>
      </li>
    </ol>

    <h3>数据集下载</h3>
<p>前往 <a href="https://ai.atomgit.com/OpenLET/Embodied-Data-Manipulation-Challenge/tree/main/sim">数据集下载</a></p>

    <h3>LeRobot 数据目录结构说明</h3>
    <p>执行脚本后，会生成标准 LeRobot 格式数据集。目录结构如下：</p>
    <details class="manual-data-details"><summary>查看完整代码 / 数据结构</summary><pre><code>lerobot/
├── data/
│   └── chunk-000/
│       └── file-000.parquet          # 机器人状态/动作等结构化数据
├── meta/
│   ├── episodes/
│   │   └── chunk-000/
│   │       └── file-000.parquet      # 每个 episode 的元信息（起止帧、长度等）
│   ├── info.json                     # 数据集整体信息（fps、shape、特征定义等）
│   ├── stats.json                    # 各字段的统计量（均值/方差/min/max）
│   └── tasks.parquet                 # 任务描述表
└── videos/
    ├── observation.images.head_cam_h/
    │   └── chunk-000/
    │       ├── file-000.mp4 ... file-016.mp4   # 头部相机视频，共 17 个分片
    ├── observation.images.wrist_cam_r/
    │   └── chunk-000/
    │       ├── file-000.mp4 ... file-015.mp4   # 腕部相机视频，共 16 个分片</code></pre></details>

    <h3>info.json 数据特征说明</h3>
    <p><code>info.json</code> 文件中记录了当前所有可用的数据特征的格式。主要可用特征如下：</p>
    <details class="manual-data-details"><summary>查看完整代码 / 数据结构</summary><pre><code>{
    "codebase_version": "v3.0",
    "robot_type": "kuavo-5w",
    "total_episodes": 200,
    "total_frames": 264081,
    "total_tasks": 1,
    "chunks_size": 1000,
    "data_files_size_in_mb": 100,
    "video_files_size_in_mb": 200,
    "fps": 10,
    "splits": {
        "train": "0:200"
    },
    "data_path": "data/chunk-{chunk_index:03d}/file-{file_index:03d}.parquet",
    "video_path": "videos/{video_key}/chunk-{chunk_index:03d}/file-{file_index:03d}.mp4",
    "features": {
        "observation.state": {
            "dtype": "float32",
            "shape": [
                18
            ],
            "names": {
                "state_names": [
                    "zarm_r1_link",
                    "zarm_r2_link",
                    "zarm_r3_link",
                    "zarm_r4_link",
                    "zarm_r5_link",
                    "zarm_r6_link",
                    "zarm_r7_link",
                    "right_sg100_1",
                    "right_sg100_2",
                    "right_sg100_3",
                    "right_sg100_4",
                    "right_sg100_5",
                    "right_sg100_6",
                    "right_sg100_7",
                    "right_sg100_8",
                    "right_sg100_9",
                    "right_sg100_10",
                    "right_sg100_11"
                ]
            }
        },
        "action": {
            "dtype": "float32",
            "shape": [
                21
            ],
            "names": {
                "action_names": [
                    "zarm_r1_link",
                    "zarm_r2_link",
                    "zarm_r3_link",
                    "zarm_r4_link",
                    "zarm_r5_link",
                    "zarm_r6_link",
                    "zarm_r7_link",
                    "right_sg100_1",
                    "right_sg100_2",
                    "right_sg100_3",
                    "right_sg100_4",
                    "right_sg100_5",
                    "right_sg100_6",
                    "right_sg100_7",
                    "right_sg100_8",
                    "right_sg100_9",
                    "right_sg100_10",
                    "right_sg100_11",
                    "vx",
                    "vy",
                    "vyaw"
                ]
            }
        },
        "observation.images.head_cam_h": {
            "dtype": "video",
            "shape": [
                3,
                480,
                640
            ],
            "names": [
                "channels",
                "height",
                "width"
            ],
            "info": {
                "video.height": 480,
                "video.width": 640,
                "video.codec": "av1",
                "video.pix_fmt": "yuv420p",
                "video.is_depth_map": false,
                "video.fps": 10,
                "video.channels": 3,
                "has_audio": false
            }
        },
        "observation.images.wrist_cam_r": {
            "dtype": "video",
            "shape": [
                3,
                480,
                640
            ],
            "names": [
                "channels",
                "height",
                "width"
            ],
            "info": {
                "video.height": 480,
                "video.width": 640,
                "video.codec": "av1",
                "video.pix_fmt": "yuv420p",
                "video.is_depth_map": false,
                "video.fps": 10,
                "video.channels": 3,
                "has_audio": false
            }
        },
        "timestamp": {
            "dtype": "float32",
            "shape": [
                1
            ],
            "names": null
        },
        "frame_index": {
            "dtype": "int64",
            "shape": [
                1
            ],
            "names": null
        },
        "episode_index": {
            "dtype": "int64",
            "shape": [
                1
            ],
            "names": null
        },
        "index": {
            "dtype": "int64",
            "shape": [
                1
            ],
            "names": null
        },
        "task_index": {
            "dtype": "int64",
            "shape": [
                1
            ],
            "names": null
        }
    }
}</code></pre></details>
  </section>
</section>

<section id="faq">
  <h1 id="manual-section-23">常见问题</h1>
  <p><strong>找不到数据或环境？</strong> 先核对自己打开的是本届任务页、当前赛季和正确版本；旧手册的仓库、OSS 路径和密钥不适用于本届。</p>
  <p><strong>本地有分，线上没有？</strong> 本地分只用于调试。检查评测状态、提交赛项和运行日志；只有官方评测成功并复核后的成绩才进入榜单。</p>
  <p><strong>能否用公开模型或自行采集的数据？</strong> 允许不同任务采用不同方案；外部模型、数据及预训练资源的使用边界以正式参赛规则为准，提交时保留来源说明。</p>
  <p><strong>能否只参加仿真赛？</strong> 可以。冬季赛本身只设仿真；春季真机赛需达到解锁条件。</p>
  <p><strong>真机赛怎么参加？</strong> 真机赛计划于春季开放。队伍达到当期仿真解锁条件后，可选择预约地方训练场调试，也可直接准备正式提交。地方训练场帮助检查方案能否在机器人上运行，不产生正式成绩。正式评测在官方主场按统一规则执行，复核后上榜。具体预约城市、可用机时、安全要求和正式评测配额将在真机赛规则中公布。</p>

  <h2>补充常见问题</h2>

  <h3>仿真运行与显示</h3>
  <p><strong>Q：启动仿真时报 <code>xhost: unable to open display ":1"</code>，怎么办？</strong></p>
  <p>A：<code>DISPLAY</code> 指向了不存在的图形桌面。先检查实际显示编号：</p>
  <pre><code>ls /tmp/.X11-unix/
</code></pre>
  <p>输出 <code>X0</code> 就使用 <code>:0</code>，输出 <code>X1</code> 就使用 <code>:1</code>。这台服务器检查时只有 <code>X0</code>，应执行：</p>
  <pre><code>export DISPLAY=:0
./run-scene1.sh task
</code></pre>
  <p><code>export DISPLAY</code> 只是指定桌面地址，不会创建图形桌面。如果编号正确仍报错，需要检查访问权限。</p>

  <h3>Python / ROS 环境与导入</h3>
  <p><strong>Q：导入 SDK 时报 <code>No module named 'kuavo_msgs'</code>，怎么办？</strong></p>
  <p>A：<code>kuavo_msgs</code> 是机器人工作空间编译生成的消息包。激活 Conda 或只加载系统 ROS，不会自动加载这个项目的消息包。</p>
  <p>在同一个终端执行：</p>
  <pre><code>conda activate letools
source /opt/ros/noetic/setup.bash
source ~/kuavo-workspace/kuavo-ros-opensource/devel/setup.bash
</code></pre>
  <p>然后重新运行导入检查。此次已验证加载工作空间后，消息包可以被找到。</p>

  <p><strong>Q：运行 <code>eval.py</code> 报 <code>No module named 'kuavo_deploy.utils'</code>，为什么增加 <code>PYTHONPATH</code> 就好了？</strong></p>
  <p>A：子脚本加载了 <code>site-packages</code> 中不完整的同名包。把项目根目录放在搜索路径前面，就能找到当前项目中的完整代码：</p>
  <pre><code>cd /home/leju_kuavo/yuto/LeTools-Learning
export PYTHONPATH="$PWD${PYTHONPATH:+:$PYTHONPATH}"
python kuavo_deploy/eval.py
</code></pre>
  <p><code>$PWD</code> 表示当前目录，后半部分保留已有路径，<code>export</code> 让子进程继承设置。这条命令不安装任何东西，通常只对当前终端及其子进程生效。</p>

  <p><strong>Q：为什么日志输出到这里就不动了？我们如何修复的？</strong></p>
  <p>A：已复现 ROS Noetic 的日志函数 <code>findCaller()</code> 在 Python 3.12 下进入死循环，导致 CPU 持续占用、日志停止更新。</p>
  <p>已在项目的共享日志模块中加入兼容处理：</p>
  <pre><code>import sys

if sys.version_info &gt;= (3, 12):
    ros_logging = sys.modules.get("rosgraph.roslogging")
    if ros_logging is not None:
        ros_logging.RospyLogger.findCaller = logging.Logger.findCaller
</code></pre>
  <p>普通推理和自动评测都会加载该模块，因此都能生效。回归检查及两个入口的帮助命令已通过，没有修改系统 ROS 文件。</p>

  <h3>部署、评测与失败判定</h3>
  <p><strong>Q：评测时报 <code>action shape must be 18</code>，原因是什么？</strong></p>
  <p>A：模型输出 21 维动作，但部署环境只接受 18 维。训练数据中的动作由以下部分组成：</p>
  <pre><code>右臂关节 7 维 + SG100 右手 11 维 + 底盘速度 3 维 = 21 维
</code></pre>
  <p>部署配置关闭了底盘控制，应将配置改为：</p>
  <pre><code class="yaml">env:
  5w_base_move: true
</code></pre>
  <p>这会同时启用模型对底盘的控制，应先在仿真中验证，不能随意截掉最后三个动作值。</p>

  <p><strong>Q：模型正常推理后，为什么 Episode 1 仍是 Fail？失败标准是什么？</strong></p>
  <p>A：评测端只有收到 <code>/simulator/success=True</code> 才判为成功。执行完推理步骤，不等于完成任务。</p>
  <p>当前 Task 3 的成功条件是全部满足：</p>
  <table class="docutils align-default">
    <thead>
      <tr>
        <th>条件</th>
        <th>判据</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>三个圆环均被抬起</td>
        <td>每个圆环高度曾达到 <code>z ≥ 0.72 m</code></td>
      </tr>
      <tr>
        <td>三个圆环均放到目标桌</td>
        <td>每个圆环位置曾进入 <code>x∈[0.42,0.82]</code>、<code>y∈[0.49,1.21]</code>、<code>z∈[0.80,0.90]</code> 米</td>
      </tr>
      <tr>
        <td>底盘到达目标区域三次</td>
        <td>进入 <code>x∈[-0.30,0.20]</code>、<code>y∈[0.95,1.35]</code> 米的区域至少三次；持续停留不会重复计数</td>
      </tr>
    </tbody>
  </table>
  <p>这轮配置最多执行 200 步、频率为 10 Hz，约有 20 秒执行时间。日志执行到 <code>Step 199</code> 后仍未收到成功信号，因此判为 Fail。</p>
  <p>这里的 <code>return code: 0</code> 是代码自定义的任务失败结果。具体哪项条件未满足，需要结合录像和仿真端评分记录判断。</p>

  <h3>打包与 Docker</h3>
  <p><strong>Q：<code>conda-pack</code> 提示 Conda 管理的文件被删除或覆盖，怎么办？</strong></p>
  <p>A：通常是 pip 覆盖了 Conda 管理的包，使安装内容与 Conda 记录不一致。</p>
  <p>此次后续检查时，当前 <code>letools</code> 的文件检查已经通过，但没有执行实际压缩。先确认变量：</p>
  <pre><code>echo "$SOURCE_ENV"
echo "$ENV_ARCHIVE"
</code></pre>
  <p>确认目标确实是 <code>letools</code>、输出路径正确后，重新执行：</p>
  <pre><code>conda-pack -n letools -o "$ENV_ARCHIVE"
</code></pre>
  <p>如果仍报错，应核对实际包版本和 Conda 记录，再处理冲突，不应直接跳过文件检查。</p>

  <p><strong>Q：宿主机能导入 SDK，为什么 Docker 构建仍报缺少 <code>kuavo_msgs</code>？</strong></p>
  <p>A：Conda 打包不会包含环境目录外的 ROS 工作空间文件。已确认 <code>myenv.tar.gz</code> 中没有 <code>kuavo_msgs</code> 和 <code>ocs2_msgs</code>，Dockerfile 也没有单独复制它们。</p>
  <p>可以在构建目录准备消息包：</p>
  <pre><code>cd ~/yuto/docker
mkdir -p LeTools-Learning/ros_msgs

cp -a ~/kuavo-workspace/kuavo-ros-opensource/devel/lib/python3/dist-packages/{kuavo_msgs,ocs2_msgs} \
  LeTools-Learning/ros_msgs/
</code></pre>
  <p>将 Dockerfile 的搜索路径改为：</p>
  <pre><code class="dockerfile">ENV PYTHONPATH="/root/letools-learning:/root/letools-learning/ros_msgs"
</code></pre>
  <p>现有的项目复制指令会把消息包带入镜像，再重新构建：</p>
  <pre><code>docker build -t letools_v0:latest .
</code></pre>
  <p>这是针对消息包缺失的处理办法；此次没有代为修改 Dockerfile 或重建镜像，<code>cv_bridge</code> 的兼容性仍需单独验证。</p>
<h3>从本地源码重新安装 Kuavo SDK</h3>

<p><strong>Q：如何从本地源码重新安装 Kuavo SDK，并避免改动已有依赖？</strong></p>

<p>A：先激活目标环境，再执行：</p>

<pre><code>conda activate letools

KUAVO_HUMANOID_SDK_VERSION=1.3.3 python -m pip install \
  --no-deps --no-build-isolation --force-reinstall \
  "/home/leju_kuavo/kuavo-workspace/kuavo-ros-opensource/src/kuavo_humanoid_sdk"
</code></pre>

<p>这条命令从机器人工作空间的本地源码安装 SDK，各参数含义如下：</p>

<ul>
  <li><code>KUAVO_HUMANOID_SDK_VERSION=1.3.3</code>：向安装脚本传入版本号。</li>
  <li><code>--no-deps</code>：不安装或升级依赖，保留现有依赖版本。</li>
  <li><code>--no-build-isolation</code>：使用当前环境的构建工具，不创建临时构建环境。</li>
  <li><code>--force-reinstall</code>：即使已安装相同版本，也重新安装。</li>
</ul>

<p><code>python -m pip</code> 确保安装到当前 Python 对应的环境。<strong>这条命令只重装 SDK，不会自动带入工作空间生成的 <code>kuavo_msgs</code>、<code>ocs2_msgs</code>，使用时仍需加载对应 ROS 工作空间。</strong></p>

<h2>提交前作品自检脚本</h2>
<p>本脚本用于检查比赛作品 ZIP 是否能正常解压、加载镜像、启动容器和进入评测程序。检测通过只表示提交包在本机具备可运行条件，不替代官方评测，最终成绩以比赛官网评测结果为准。</p>

<h3>使用说明</h3>
<ol>
  <li>
    <strong>准备电脑</strong>
    <p>使用已安装 Python 3、Docker、NVIDIA 驱动和 NVIDIA Container Toolkit 的 Linux 电脑。</p>
  </li>
  <li>
    <strong>把两个文件放在同一个文件夹</strong>
    <p>例如：</p>
    <pre><code>作品检测/
├── check_submission.py
└── submission.zip</code></pre>
    <p><code>check_submission.py</code> 是检测脚本，<code>submission.zip</code> 是待检测的作品。</p>
  </li>
  <li>
    <strong>在这个文件夹打开终端</strong>
    <p>打开文件夹，在空白处点击鼠标右键，选择“在终端中打开”。</p>
  </li>
  <li>
    <strong>输入检测命令，按回车</strong>
    <pre><code>python3 check_submission.py submission.zip</code></pre>
    <p>如果作品叫 <code>我的作品.zip</code>，就输入：</p>
    <pre><code>python3 check_submission.py "我的作品.zip"</code></pre>
    <p>文件名包含空格时，也要用英文双引号括起来。</p>
  </li>
  <li>
    <strong>等待并查看结果</strong>
    <p>镜像文件较大时，解压和加载需要一些时间，终端可能暂时没有新输出。启动脚本执行后，镜像加载和容器启动最多等待 <strong>10 分钟</strong>。</p>
    <ul>
      <li>各项均显示“通过：……”：本次检测通过。</li>
      <li>出现“未通过：……”：检测失败，根据后面的原因处理。</li>
      <li>检测结束、重新出现可以输入命令的提示符：程序已经退出。</li>
    </ul>
    <p>检测结束后，脚本会尝试清理测试容器，加载的镜像会保留。请使用专门的测试电脑，避免作品启动脚本影响已有的同名容器。</p>
    <figure class="align-default">
      <a class="reference internal image-reference" href="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/8b06024eb7cf0bd29f57b18c70a0499f.jpg">
        <img alt="提交前作品自检脚本运行结果示例" src="https://openlet.openatom.tech/api/v1/event-manual-assets/openlet/8b06024eb7cf0bd29f57b18c70a0499f.jpg">
      </a>
      <figcaption>
        <p><span class="caption-text">提交前作品自检脚本运行结果示例。</span></p>
      </figcaption>
    </figure>
  </li>
</ol>
<p>检测结束后，脚本会尝试清理测试容器，加载的镜像会保留。请使用专门的测试电脑，避免作品启动脚本影响已有的同名容器。</p>

<h3>检测脚本</h3>
<p>将以下内容保存为 <code>check_submission.py</code>，与待检测 ZIP 放在同一目录：</p>
<pre><code>#!/usr/bin/env python3
"""Check an OpenLET submission on a Linux machine with Docker and NVIDIA GPU."""
import argparse
import os
import pty
import re
import select
import signal
import subprocess
import sys
import tempfile
import time
import zipfile
from pathlib import Path


def run(*args, **kwargs):
    return subprocess.run(args, text=True, stdout=subprocess.PIPE, stderr=subprocess.STDOUT, **kwargs)


def check_zip(archive, destination):
    with zipfile.ZipFile(archive) as z:
        entries = z.infolist()
        names = [item.filename for item in entries]
        if (len(entries) != 2 or any(item.is_dir() or '/' in item.filename or '\\' in item.filename for item in entries)
                or len(set(names)) != 2 or 'run_with_gpu.sh' not in names):
            raise ValueError('ZIP 根目录必须只有一个 .tar 文件和 run_with_gpu.sh')
        tar = next((name for name in names if name.endswith('.tar')), None)
        if not tar:
            raise ValueError('未找到 .tar 镜像文件')
        z.extractall(destination)  # Reading all bytes verifies the ZIP CRC.
        return tar


def docker(*args, **kwargs):
    result = run('docker', *args, **kwargs)
    if result.returncode:
        raise RuntimeError(result.stdout.strip() or 'docker 命令失败')
    return result.stdout


def container_ids():
    return set(docker('ps', '-aq', '--no-trunc').split())


def eval_check(container):
    # Keep stdin open while eval.py runs its interactive controller.
    # Bash loads the image's BASH_ENV (ROS and Python environment).
    proc = subprocess.Popen(['docker', 'exec', '-i', container,
                             'bash', '-c', 'python kuavo_deploy/eval.py'],
                            stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.STDOUT,
                            start_new_session=True)
    output = bytearray()
    try:
        proc.stdin.write(b'3\n')
        proc.stdin.flush()
        deadline = time.monotonic() + 20
        launched_at = None
        while time.monotonic() &lt; deadline:
            ready, _, _ = select.select([proc.stdout], [], [], 0.2)
            if ready:
                chunk = os.read(proc.stdout.fileno(), 65536)
                if chunk:
                    output.extend(chunk)
            text = output.decode('utf-8', errors='replace')
            if re.search(r'Traceback \(most recent call last\)|\b\w*(?:Error|Exception)\b|\b(?:FATAL|failed)\b|报错|错误|异常|失败', text, re.I):
                raise RuntimeError('评测入口输出错误：\n' + text[-4000:])
            if '任务已启动' in text and launched_at is None:
                launched_at = time.monotonic()
            if proc.poll() is not None:
                raise RuntimeError('评测入口提前退出：\n' + text[-4000:])
            if launched_at is not None and time.monotonic() - launched_at &gt;= 5:
                break
        else:
            raise RuntimeError('未在 20 秒内看到自动评测任务启动：\n' + output.decode('utf-8', errors='replace')[-4000:])
        print('通过：评测入口选择 3 后启动，观察 5 秒未输出错误')
    finally:
        if proc.poll() is None:
            proc.terminate()
            try:
                proc.wait(timeout=3)
            except subprocess.TimeoutExpired:
                proc.kill()
                proc.wait()


def main():
    parser = argparse.ArgumentParser(description='检查 OpenLET 提交 ZIP（需 Linux、Docker 和 NVIDIA GPU）')
    parser.add_argument('zip', type=Path, help='选手提交的 ZIP 文件')
    args = parser.parse_args()
    before = set()
    started = None
    events = None
    created = set()
    try:
        with tempfile.TemporaryDirectory(prefix='openlet-check-') as tmp:
            tar = check_zip(args.zip.resolve(), tmp)
            print('通过：ZIP 完整，根目录包含两个要求的文件', flush=True)
            script = Path(tmp, 'run_with_gpu.sh')
            syntax = run('bash', '-n', str(script))
            if syntax.returncode:
                raise RuntimeError('启动脚本语法错误：\n' + syntax.stdout)
            print('通过：启动脚本 Bash 语法', flush=True)
            before = container_ids()
            loaded = docker('load', '-i', str(Path(tmp, tar)))
            refs = re.findall(r'^Loaded image(?: ID)?:\s*(.+)$', loaded, re.M)
            if not refs:
                raise RuntimeError('镜像已加载但无法识别镜像名称或 ID：\n' + loaded)
            image_ids = {docker('image', 'inspect', '--format', '{{.Id}}', ref.strip()).strip() for ref in refs}
            print('通过：TAR 镜像可以加载', flush=True)
            # The submitted launcher may remain attached to an interactive container.
            with tempfile.TemporaryFile() as launcher_log, tempfile.TemporaryFile(mode='w+') as event_log:
                events = subprocess.Popen(['docker', 'events', '--filter', 'type=image', '--filter', 'event=load', '--format', '{{.Actor.ID}}'], stdout=event_log, stderr=subprocess.DEVNULL, start_new_session=True)
                time.sleep(0.5)
                master, slave = pty.openpty()
                try:
                    started = subprocess.Popen(['bash', str(script)], cwd=tmp, stdin=slave,
                                               stdout=slave, stderr=slave, start_new_session=True)
                finally:
                    os.close(slave)
                deadline = time.monotonic() + 600
                candidates = []
                loaded_by_script = set()
                while time.monotonic() &lt; deadline:
                    if select.select([master], [], [], 0)[0]:
                        try:
                            launcher_log.write(os.read(master, 65536))
                        except OSError:
                            pass
                    new_ids = container_ids() - before
                    candidates = []
                    for cid in new_ids:
                        info = docker('inspect', '--format', '{{.State.Running}} {{.Image}}', cid).split()
                        if len(info) == 2 and info[0] == 'true' and info[1] in image_ids:
                            candidates.append(cid)
                    if candidates:
                        created.update(candidates)
                        event_log.flush()
                        event_log.seek(0)
                        loaded_by_script = set(event_log.read().splitlines())
                        if loaded_by_script &amp; image_ids:
                            break
                    if started.poll() is not None and started.returncode != 0:
                        break
                    time.sleep(0.5)
                if len(candidates) != 1 or not loaded_by_script.intersection(image_ids):
                    launcher_log.seek(0)
                    log = launcher_log.read().decode('utf-8', errors='replace')
                    raise RuntimeError('启动脚本未启动唯一的提交镜像容器：\n' + log[-4000:])
                container = candidates[0]
                env = docker('inspect', '--format', '{{range .Config.Env}}{{println .}}{{end}}', container).splitlines()
                if 'ROS_MASTER_URI=http://127.0.0.1:11311' not in env or 'ROS_IP=127.0.0.1' not in env:
                    raise RuntimeError('容器的 ROS_MASTER_URI 或 ROS_IP 不符合要求')
                print('通过：启动脚本启动了提交镜像，容器 ROS 环境变量正确', flush=True)
                try:
                    eval_check(container)
                finally:
                    os.close(master)
        return 0
    except (OSError, ValueError, RuntimeError, zipfile.BadZipFile, subprocess.SubprocessError) as exc:
        print(f'未通过：{exc}', file=sys.stderr)
        return 1
    finally:
        if started and started.poll() is None:
            os.killpg(started.pid, signal.SIGTERM)
            try:
                started.wait(timeout=3)
            except subprocess.TimeoutExpired:
                os.killpg(started.pid, signal.SIGKILL)
                started.wait()
        if events and events.poll() is None:
            events.terminate()
            events.wait(timeout=3)
        if created:
            result = run('docker', 'rm', '-f', *created)
            if result.returncode:
                print('提示：无法自动清理检测容器，请手动检查。', file=sys.stderr)



if __name__ == '__main__':
    sys.exit(main())
</code></pre>

</section></article>