## nginx patch使用说明

### 1. clone nginx
```
git clone https://github.com/chundonglinlin/nginx.git nginx
```

### 2. 切换feature分支

```
cd nginx
git reset --hard origin/feature-nginx-1.17.5-patch
```

切换到feature-nginx-1.17.5-patch，可以看到针对1.17.5的patch已经打上去了

当前已经支持的feature分支包括：
* 1.17.5 [patch](https://github.com/chundonglinlin/nginx/commit/00dac88c459b189da59fd5160b3a3ed6e10482ce.patch)

### 3. 获取patch
1. 在以上分支后的链接上点击右键,选择"另存为"(Save Link As...)
2. 按照如下命令获取
```
cd nginx
git reset --hard origin/feature-nginx-1.17.5-patch
git format-patch HEAD^
```
以上可以获取到针对feature-nginx-1.17.5-patch的nginx关于per_worker的扩展

### 4. patch说明
涉及的改动包括：
* src/core/ngx_connection.c
* src/core/ngx_connection.h
* src/http/ngx_http.c
* src/http/ngx_http_core_module.c
* src/http/ngx_http_core_module.h
* src/os/unix/ngx_process.c
* src/os/unix/ngx_process.h
* src/os/unix/ngx_process_cycle.c

在关于nginx的分支判断处，加入了per_worker。具体协议说明请见[wiki](https://github.com/chundonglinlin/nginx/wiki)


