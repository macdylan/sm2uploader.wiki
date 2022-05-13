Welcome to the sm2uploader!

在 macOS 中，如果你希望更简便的使用 sm2uploader 来发送文件到打印机，可以使用 Automator 来快速执行：

1. 在 Automator 新建 Quick Action
2. 从 Library 中拖动 Run AppleScript 到 workflow 中
3. 输入
````applescript
on run {input, parameters}
	set uploader to "/PATH/TO/sm2uploader-darwin-arm64" -- 这里填写程序路径
	set tfiles to ""
	repeat with f in input
		set p to POSIX path of f
		set tfiles to (tfiles & " " & p)
	end repeat
	
	tell application "Terminal"
		activate
		do script uploader & " " & tfiles
	end tell
	return input
end run
````
4. 保存为 SM2Upload
5. 从 Finder 选择需要上传的文件，右键 - Quick Actions - SM2Upload
6. 完成！
