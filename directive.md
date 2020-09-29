## download per-worker patch

```bash
$ cd nginx
$ wget https://github.com/chundonglinlin/nginx/commit/00dac88c459b189da59fd5160b3a3ed6e10482ce.patch 
$ git apply --stat 00dac88c459b189da59fd5160b3a3ed6e10482ce.patch  # 查看patch的情况
$ git apply --check 00dac88c459b189da59fd5160b3a3ed6e10482ce.patch # 检查patch是否能够打上，如果没有任何输出，则说明无冲突，可以打上
(注：git apply是另外一种打patch的命令，其与git am的区别是，git apply并不会将commit message等打上去，打完patch后需要重新git add和git commit，而git am会直接将patch的所有信息打上去，而且不用重新git add和git commit,author也是patch的author而不是打patch的人)
$ git apply 00dac88c459b189da59fd5160b3a3ed6e10482ce.patch
```

##  download per-worker port patch
```bash
$ wget https://github.com/chundonglinlin/nginx/commit/9a0bf47a04d58145267fa4287834484208e991d6.patch
$ git apply 9a0bf47a04d58145267fa4287834484208e991d6.patch
```

## per-worker-listener

Implements per worker listeners to make requests to
certain nginx worker. This requires `accept_mutex off`;

    worker_processes 5;

    events {
        # required by per_worker
        accept_mutex off;
    }
    ...
    http {
        ...
        server {
            # usual listener
            listen 80;

            # per-worker listener
            # 1st worker will listen 8000
            # 2nd worker will listen 8001
            # 3rd worker will listen 8002
            # 4th worker will listen 8003
            # 5th worker will listen 8005
            listen 8000 per_worker;
            ...
        }
    }