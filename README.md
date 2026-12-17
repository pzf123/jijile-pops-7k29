# 集集乐 · 照片碰一碰

**[打开游戏](https://pzf123.github.io/jijile-pops-7k29/)** · [查看游戏文件](./index.html) · [配置云端成绩](#cloud)

左右移动手指或鼠标，松开投下照片。两张相同的照片相碰会合成下一级并加分。照片堆到虚线上方停留过久，本局结束。

**只想玩的话，打开链接就行。** 当前版本没有连接数据库，也没有自动保存成绩。下面的配置供想给自己的网站加排行榜的人使用。

## 数据存在哪里？

| 内容 | 当前存放位置 | 刷新后会怎样 |
| --- | --- | --- |
| 9 张默认照片 | 已嵌入公开的 `index.html`，任何访问者都能提取 | 重新加载默认照片 |
| 点击「换照片」选的图片 | 仅在当前页面里，游戏不会上传 | 恢复默认照片，朋友看不到你临时换的图 |
| 分数、球的位置和进度 | 当前页面的内存 | 重新开局 |
| 按下文接入后的成绩 | Supabase 数据库，每次提交新增一行 | 可重新查询，不会恢复球的位置 |

GitHub Pages 负责把网页发给玩家。网页上的操作不会改写 GitHub 仓库。只想在自己的浏览器里记最高分，可以用 [localStorage](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/localStorage)，换设备或换到微信内置浏览器时记录不会自动跟过去。

<a id="cloud"></a>
## 给朋友们加一个共享成绩榜

完成后，玩家在游戏结束时填昵称、点「提交成绩」，就能看到大家提交的最高 10 条记录。同一个人可以上榜多次。只保存昵称、分数、提交时间和系统生成的编号，不上传照片。

**建议先在自己的仓库副本里操作。** 需要一个 Supabase 项目和 GitHub 仓库的编辑权限。下面的例子适合朋友间娱乐。榜单公开可读，昵称可以重复，玩家也能伪造分数。请用网名，别填真实姓名或联系方式。正式比赛需要服务端验分和防刷。

### 1. 建一个数据库

1. 打开 [Supabase 控制台](https://supabase.com/dashboard)，用 GitHub 登录。首次使用按提示创建组织，选 Free 套餐。
2. 点击 **New project**，选择组织，项目名可填 `jijile`。生成数据库密码并保存到密码管理器，选择离玩家较近的可用地区，点击 **Create new project**。
3. 等项目就绪。打开 **SQL Editor → New query**，把下一段完整复制进去，点击 **Run**。只需在空项目中执行一次。

### 2. 建成绩表并设置权限

下列规则允许未登录的玩家读取成绩和新增成绩。提交时间由数据库填写，网页不能改写或删除已有记录。

```sql
begin;
create table public.jijile_scores (
  id uuid primary key default gen_random_uuid(),
  nickname text not null check (char_length(btrim(nickname)) between 1 and 12),
  score integer not null check (score >= 0),
  created_at timestamptz not null default now()
);
alter table public.jijile_scores enable row level security;
revoke all on public.jijile_scores from public, anon, authenticated;
grant usage on schema public to anon;
grant select, insert (nickname, score) on public.jijile_scores to anon;
create policy read_scores on public.jijile_scores
  for select to anon using (true);
create policy submit_score on public.jijile_scores
  for insert to anon with check (true);
commit;
```

打开 **Table Editor → jijile_scores**。看到一张有四列的空表就对了。若提示表已存在，请先核对已有表，别删表重建。

### 3. 找到网页需要的两项配置

在项目的 **Connect** 面板找 Project URL，在 **Settings → API Keys** 找 Publishable key。两项必须来自同一项目。

| 需要复制 | 示例 | 用途 |
| --- | --- | --- |
| Project URL | `https://你的项目编号.supabase.co` | 指向数据库接口，末尾不加斜杠 |
| Publishable key | `sb_publishable_…` | 供网页访问，权限由上一步的数据库规则限制 |

**切勿把数据库密码、`sb_secret_` 或 `service_role` 放入网页、仓库或截图。** 公开网页里的所有配置都能被看到。详见 [Supabase 密钥说明](https://supabase.com/docs/guides/api/api-keys) 和 [行级安全规则](https://supabase.com/docs/guides/database/postgres/row-level-security)。

### 4. 让游戏提交成绩

用 VS Code 打开仓库里的 `index.html`，搜索 `<dialog id=end>`，将包含「再玩一局」的这一整行替换成下面这段。保留后面的游戏脚本。把两处中文占位文字替换成上一步复制的值，保留引号。

```html
<dialog id=end>
  <h2 id=result></h2>
  <p>昵称和成绩会公开展示</p>
  <input id="player" maxlength="12" placeholder="输入网名，最多12字">
  <button id="sendScore">提交成绩</button>
  <p id="notice" role="status"></p>
  <ol id="ranking"></ol>
  <button id=replay>再玩一局</button>
</dialog>
<script>
(() => {
  const url = '替换为项目网址' + '/rest/v1/jijile_scores'
  const headers = { apikey: '替换为公开密钥' }
  const find = id => document.getElementById(id)
  const send = find('sendScore'), notice = find('notice')
  let round = 0
  find('end').addEventListener('close', () => {
    round++
    send.disabled = false
    notice.textContent = ''
    find('ranking').replaceChildren()
  })
  send.onclick = async () => {
    const nickname = find('player').value.trim()
    if (!nickname) {
      notice.textContent = '请先填一个网名'
      return
    }
    const current = round
    send.disabled = true
    notice.textContent = '提交中…'
    let saved = false
    try {
      const write = await fetch(url, {
        method: 'POST',
        headers: { ...headers, 'Content-Type': 'application/json' },
        body: JSON.stringify({ nickname, score })
      })
      if (!write.ok) throw Error('写入失败 ' + write.status)
      saved = true
      const read = await fetch(url +
        '?select=nickname,score&order=score.desc,created_at.asc&limit=10',
        { headers, cache: 'no-store' })
      if (!read.ok) throw Error('读取失败 ' + read.status)
      const rows = await read.json()
      if (current !== round) return
      notice.textContent = '已保存 · 成绩前十'
      for (const row of rows) {
        const item = document.createElement('li')
        item.textContent = row.nickname + ' · ' + row.score + ' 分'
        find('ranking').append(item)
      }
    } catch (error) {
      if (current !== round) return
      send.disabled = saved
      notice.textContent = saved ? '已保存，榜单加载失败' : '未确认保存，请检查网络和配置'
      console.warn(error.message)
    }
  }
})()
</script>
```

这里的 `score` 来自游戏脚本。请把代码放在指定位置，别在浏览器控制台单独运行。点「重开」或直接点「再玩一局」不会提交成绩。

### 5. 验证，再发布

1. 保存文件，用浏览器打开本地 `index.html`，玩到本局结束。填入「测试小熊」，点击「提交成绩」。按钮会禁用，避免重复点击。
2. 回到 Supabase 的 **Table Editor → jijile_scores**，刷新表格。应能看到「测试小熊」、对应分数和时间。刷新游戏后，这一行仍在数据库里。
3. 将修改的 `index.html` 提交到自己仓库的发布分支。本仓库使用 `main`。新副本需在 **Settings → Pages** 选择 **Deploy from a branch → main → /(root)** 并保存。
4. 等 GitHub **Actions** 中的 Pages 部署成功，打开 **Settings → Pages** 显示的网址。用另一台手机提交不同昵称，确认前十名按分数从高到低排列。测试记录可由项目管理员在 Table Editor 中选中对应行删除。

## 遇到问题怎么办？

| 现象 | 先检查 |
| --- | --- |
| 结束后只有「再玩一局」 | 建表不会自动改变游戏界面。检查第 4 步代码是否已发布，刷新页面 |
| 提交失败 | 在浏览器按 F12，查看 Network 中的 `jijile_scores` 请求。401 先查公开密钥，403 查授权和策略，404 查网址、表名及 Data API 是否开放 public 架构 |
| 已保存但看不到自己 | 先查表。榜单仅显示前十条，低分可能未上榜 |
| 朋友完全打不开游戏 | 先检查 Pages 部署和手机网络。网页加载成功后才会用到 Supabase |

想停止收集成绩时，恢复原来的游戏文件并重新发布，同时在 SQL Editor 执行 `revoke insert (nickname, score) on public.jijile_scores from anon;`。要停止公开读取，再执行 `revoke select on public.jijile_scores from anon;`。这两条命令都会保留已有记录。
