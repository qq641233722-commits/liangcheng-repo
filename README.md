# 凉城源 · LiangCheng Repo

凉城出品的越狱插件源，首发插件「凉城充放电」。

## 部署到 GitHub Pages（免费）

1. 在 GitHub 新建仓库，名字建议 `liangcheng-repo`，设为 Public
2. 把本目录所有文件上传到仓库根目录
3. 仓库 Settings → Pages → Source 选 `main` 分支根目录，保存
4. 等一两分钟，你的源地址就是：
   `https://你的GitHub用户名.github.io/liangcheng-repo/`
5. 把 `update-repo.sh` 里的 `BASE_URL` 改成上面这个地址，
   在电脑上运行一次 `./update-repo.sh`，把更新后的
   `Packages*` 文件重新上传（这一步是为了让 Sileo 详情页链接正确）

## 添加到 Sileo

打开 Sileo → 软件源 → + → 输入源地址即可。
也可以打开源地址的网页，点「添加到 Sileo」。

## 发布新插件 / 新版本

1. 把 deb 放进 `debs/` 目录
2. 在 `depictions/` 里放一份 `<包名>.json` 详情页
   （照着 `com.liangcheng.chargestats.json` 改）
3. 运行 `./update-repo.sh`
4. 上传所有变更文件

## 目录结构

- `debs/` 插件 deb
- `depictions/` Sileo 详情页
- `Packages` / `Packages.gz` 等 源索引（脚本自动生成）
- `Release` 源信息
- `CydiaIcon.png` 源图标
- `index.html` 源主页
