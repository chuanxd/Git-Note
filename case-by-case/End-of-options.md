#End of options

在 Git 指令中，當你要處理的檔案名稱、branch 名稱或路徑是以 `-` 開頭時，Git 會誤把該參數當成選項(flag)來解析，這時可以使用 `--end-of-options` 告訴 Git：其後的所有參數都不是選項，請全部當成檔案名稱(路徑)處理。

##與 `--` 的差別

* `--`：分隔 revision(如 commit、branch)與 path 參數，`--` 前的當作 revision，`--` 後的當作 path。
* `--end-of-options`：完全停止解析後續的 flag，其後所有參數都當作檔案名稱/路徑。

##使用情境

假設工作目錄裡有一個檔名為 `-f` 的檔案，直接執行 `git add -f` 會被當成 `git add` 的 `-f`(forced add) flag，而不是要加入的檔案名稱。

```
//錯誤：-f 被當成 git add 的 flag
git add -f

//正確：使用 --end-of-options 明確告知 -f 是檔案名稱
git add --end-of-options -f
```

或是搭配 `--`：

```
git add -- -f
```

##branch 名稱以 `-` 開頭

同樣的，當 branch 名稱以 `-` 開頭時也可以使用 `--end-of-options`：

```
git checkout --end-of-options -b
```

##參考

* git 文件：`--end-of-options`
* https://nesbitt.io/2026-07-21/end-of-options.html
