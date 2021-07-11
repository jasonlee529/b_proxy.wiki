# 安装客户端
官网指引，下载windows版[ruby](https://github-releases.githubusercontent.com/78153411/527ce380-e103-11eb-80af-95590366c0d9?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20210710%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20210710T133049Z&X-Amz-Expires=300&X-Amz-Signature=a267b0e1a0b912b98051e5e19756a5106a468b929cfef3700caf599070a82718&X-Amz-SignedHeaders=host&actor_id=9070361&key_id=0&repo_id=78153411&response-content-disposition=attachment%3B%20filename%3Drubyinstaller-devkit-3.0.2-1-x64.exe&response-content-type=application%2Foctet-stream)

```
gem install travis
```

# 登录
``` shell
travis login --github-token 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
 travis whoami

 travis env list
 ssh-copy-id -i ~/.ssh/id_rsa.pub web@116.196.86.186 -p 3222

travis encrypt-file ~/.ssh/id_rsa.pub --add --com --repo=jasonlee529/b_proxy
```