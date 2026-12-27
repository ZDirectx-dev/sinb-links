# sinb.new.tg 短链站

`sinb.new.tg` 的短链接站，GitHub Pages 托管。只放公开链接，跳转目标在源码中明文可见，不要放私密地址。

## 现有短链

- `/nav` → http://sinb.bbroot.com/（导航站）
- `/gh` → https://github.com/ZDirectx-dev

## 加一条短链

新建文件夹 `<名字>/index.html`，内容照 `gh/index.html` 改目标地址即可；再到根 `index.html` 加一行。

## DNS（DNSHE 后台）

`@` CNAME 到 `zdirectx-dev.github.io`（GitHub 把 sinb.new.tg 当子域名，只认 CNAME），`www` 同样 CNAME。
