Do việc sử dụng multiple apps trong 1 repo không có vẻ hiệu quả lắm (không UT đc, không AOT build đc...) nên anh đã tách lại các apps này thành 5 repos:

- Account: https://github.com/dgmteam/iagency-account
- Admin: https://github.com/dgmteam/iagency-admin
- Media: https://github.com/dgmteam/iagency-media
- Organization: https://github.com/dgmteam/iagency-organization
- Common: https://github.com/dgmteam/iagency-common

Riêng repo Common là để store những thứ common cho project IAgency và được add vào các repo khác dưới dạng git submodule, vì thế nên khi Pull, nhớ update cả Submodule:

- `git pull // update main repo`
- `git submodule init`
- `git submodule update --recursive --remote // update all submodules to latest` -> hoặc có thể vào tận nơi submodule này locate (./src/common) và run `git pull`

Hoặc clone tất cả trong 1 lệnh (với các repo chưa clone)
```
git clone --recursive ...
```

Khi mọi người thay đổi code trong `./src/common` thì cũng cần vào đó để commit code lên repo `iagency-common` nữa.

## Update common repository

*Sau khi pull request vào branch iagency-common* và được merge các đồng chí cần update lại reference trên các repo chức năng tương ứng.

Để xem common hiện tại đang nối với commit nào trên `iagency-common` dùng lệnh
```
git submodule status
```

Để update submodule keep track với commit mới nhất dùng lệnh
```
git submodule update --remote
```

Hiện iagency-organization đã được thiết lập để lấy commit từ branch develop(*)

Sau khi update commit thay đổi
```
git add src/commit
git commit -m "update common submodule"
git push
```
travis sẽ fetch submodule tương ứng khi build.



---
**NOTE**

(*) Config submodule keeptrack với branch nào nằm trong file `.gitmodules`
```
[submodule "src/common"]
	path = src/common
	url = https://github.com/dgmteam/iagency-common.git
        branch = develop
```

- Nếu không chỉ định branch, lệnh `git submodule update --remote` sẽ fetch từ master.
- Nếu set `branch = .`, common sẽ track từ branch cùng tên với branch hiện tại trong repo cha

