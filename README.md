文件说明
- index.html：网页主文件
- Dockerfile：用于容器部署网页

运行方式
使用 Docker 运行：
bash
docker build -t my-homepage .
docker run -d -p 8080:80 my-homepage