# 修改网站目录下这个文件 
/app/Utils/AppURI.php
---
搜索
```php
if ($item['net'] == 'ws') {
                    $return['network'] = 'ws';
                    $return['ws-opts']['path'] = $item['path'];
```
将代码替换成
---
```php
if ($item['net'] == 'ws') {
                    $return['network'] = 'ws';
                    $return['ws-opts']['path'] = $item['path'];
                    $return['ws-opts']['headers']['Host'] = ($item['host'] != '' ? $item['host'] : $item['add']);
                    $return['ws-path'] = $item['path'];
                    $return['ws-headers']['Host'] = ($item['host'] != '' ? $item['host'] : $item['add']);
                }
```
就可以完美兼容新旧版clash