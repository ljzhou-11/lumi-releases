# Lumi

Formerly called 「AI 记忆存档」 (AI Memory Archive).

Lumi quietly saves your Claude Code and Codex conversations as readable text files, and can also back up the raw data. When you switch computers or reinstall, the work you did with AI isn't lost.

<p>
  <a href="https://github.com/ljzhou-11/lumi-releases/releases/latest/download/Lumi-Setup.exe"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ljzhou-11/lumi-releases/releases/latest/download/Lumi-Mac.dmg"><b>⬇ Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ljzhou-11/lumi-releases/releases">All versions</a>
</p>

- **Windows**: Windows 10 / 11, 64-bit.
- **Mac**: Apple silicon (M1 or later), macOS 11 or later.

Lumi is still in testing.

## What it does

- Every 30 minutes, saves each Claude Code and Codex conversation as a Markdown file, organized by project and month.
- Can also keep a weekly full backup of the raw data. It's off at first because each backup is large; turn it on in Settings.
- Only adds, never deletes. If something looks wrong, Lumi tells you instead of overwriting.
- Saves to a folder you choose on your computer. Lumi doesn't send your conversations anywhere.

## Installing on Windows

1. Download `Lumi-Setup.exe` and open it.
2. Windows may show **"Windows protected your PC"**. The installer isn't code-signed yet, so Windows doesn't recognize it. Click **More info**, then **Run anyway**.
3. No administrator rights are needed, and you don't need to install Python or anything else: it all comes inside the installer.
4. Lumi opens with a few welcome steps. When you click **Start protecting**, choose the folder where your archive goes. The first save happens within 30 minutes.

The Windows app doesn't update itself yet. Download the new version from this page when one comes out. Uninstalling removes the app and its scheduled saving, and keeps your archive.

## Installing on Mac

1. Download `Lumi-Mac.dmg`, open it, and drag **AI 记忆存档** into **Applications**. (The app inside still has its old name.)
2. Open it from **Applications**, not from the disk image. If you open it straight from the disk image, it can't set up saving every 30 minutes.
3. The app isn't notarized by Apple yet, so the first time macOS says it can't verify the app. Click **Done**.
4. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to AI 记忆存档. Confirm with your password. You only do this once.
5. Follow the setup and choose the folder where your archive goes.

If macOS says the app **"is damaged and can't be opened"**, open Terminal, run the line below, then open the app again:

```
xattr -cr "/Applications/AI 记忆存档.app"
```

The Mac app doesn't update itself yet. Download the new version from this page when one comes out.

---

## 中文说明

Lumi 原名「AI 记忆存档」。它会自动把你和 Claude Code、Codex 的聊天记录存成看得懂的文字档案，还可以备份原始数据。换电脑、重装系统时，和 AI 一起工作的过程不会丢。

[**⬇ 下载 Windows 版**](https://github.com/ljzhou-11/lumi-releases/releases/latest/download/Lumi-Setup.exe)　　[**⬇ 下载 Mac 版**](https://github.com/ljzhou-11/lumi-releases/releases/latest/download/Lumi-Mac.dmg)

目前还在测试中。

- 每 30 分钟把每个对话存成一份 Markdown 文件，按项目和月份分好。
- 还可以每周把原始数据完整备份一次。每份备份很大，所以一开始是关着的，需要时在「设置」里打开。
- 只增不删。发现不对劲时会提醒你，不会覆盖旧档案。
- 存在你自己选的文件夹里，不会把聊天内容发到任何地方。

**Windows**（Windows 10 / 11，64 位）：
1. 下载并打开 `Lumi-Setup.exe`。
2. 如果弹出「Windows 已保护你的电脑」，点「更多信息」，再点「仍要运行」。安装包还没有代码签名，所以 Windows 不认识它。
3. 不需要管理员权限，也不用另外装 Python，需要的东西都在安装包里。
4. 打开后按引导走，点「开始保护」时选一个存放档案的文件夹。30 分钟内会存第一次。

Windows 版暂时不会自己更新，有新版本时要回这里重新下载。卸载时会删掉程序和定时存档，已经存好的档案会留着。

**Mac**（需要 M1 或更新的苹果芯片，macOS 11 或更新）：
1. 打开 dmg，把「AI 记忆存档」拖进「应用程序」（里面的 app 还叫旧名字）。
2. 从「应用程序」里打开，不要直接在 dmg 里打开，否则每 30 分钟自动存档设置不上。
3. 第一次打开时，Mac 会提示无法验证这个 app，点「完成」。
4. 到「系统设置 → 隐私与安全性」，往下翻，在「AI 记忆存档」旁边点「仍要打开」，输入开机密码确认。只需要做这一次。
5. 按引导选一个存放档案的文件夹。

如果提示 app「已损坏，无法打开」，打开「终端」，运行下面这一行，再重新打开 app：

```
xattr -cr "/Applications/AI 记忆存档.app"
```

Mac 版暂时不会自己更新，有新版本时要回这里重新下载。

---

This repository only hosts the installers. The source code is private.
