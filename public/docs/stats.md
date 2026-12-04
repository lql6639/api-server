# 站点统计接口（/v1/stats）

站点 PV / UV 统计，数据存 Cloudflare D1 数据库。**读写均公开**，替代已停止服务的第三方统计（不蒜子）。

## 端点

| 方法   | 路径        | 说明                     | 鉴权 |
| ------ | ----------- | ------------------------ | ---- |
| `GET`  | `/v1/stats` | 读取站点统计             | 公开 |
| `POST` | `/v1/stats` | 上报一次访问（页面加载） | 公开 |

## 统计口径

| 字段      | 含义        | 计算方式                                        |
| --------- | ----------- | ----------------------------------------------- |
| `site_pv` | 总访问量 PV | `stats_pages` 全表 `pv` 之和                    |
| `page_pv` | 总阅读量 PV | `stats_pages` 中 `path <> '/'` 的 `pv` 之和     |
| `visitor` | 总访客量 UV | `stats_visitors` 全表 `visits` 之和             |
| `site_uv` | 总访客数 UV | `stats_visitors` 独立访客数（`visitor` 去重）   |
| `path_pv` | 单页 PV     | 带 `?path=` 时返回，`stats_pages` 该路径的 `pv` |

- 访客标识：`IPv4 /24`、`IPv6 /48` 网段 + `User-Agent` 做 SHA-256 后取前 24 位，同一标识只占一行，不存原始 IP。
- 爬虫 / 预渲染 / 命令行 UA（bot、spider、crawler、curl、wget 等）不计入，返回 `{ "skipped": true }`。

## 调用示例

### 读取统计（公开）

```bash
curl 'https://server.lovlin.cn/v1/stats'
curl 'https://server.lovlin.cn/v1/stats?path=/posts/2026/0921'
```

带 `?path=` 时额外返回该路径（不含 `page_pv` 的含义，两者互不影响）：

```json
{
  "success": true,
  "data": {
    "site_pv": 1280,
    "page_pv": 860,
    "visitor": 316,
    "site_uv": 41,
    "path": "/posts/2026/0921",
    "path_pv": 42
  }
}
```

### 上报访问（公开）

```bash
curl -X POST 'https://server.lovlin.cn/v1/stats'
  -H 'Content-Type: application/json'
  -d '{"path":"/posts/2026/0921.html"}'
```

前端调用：

```js
fetch("https://server.lovlin.cn/v1/stats", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ path: location.pathname }),
  keepalive: true,
});
```

## 响应

### 读取

```json
{
  "success": true,
  "data": {
    "site_pv": 1280,
    "page_pv": 860,
    "visitor": 316,
    "site_uv": 41
  }
}
```

### 上报

返回上报后的最新统计，结构与 `GET` 一致（省一次请求）。

## 错误响应

| 状态码 | 场景                       |
| ------ | -------------------------- |
| `429`  | 触发限流（100 次 / 60 秒） |
| `500`  | 数据库未绑定 / 写入失败    |

```json
{ "success": false, "message": "统计数据库未绑定" }
```

## 数据表

| 表               | 说明                                                                                   |
| ---------------- | -------------------------------------------------------------------------------------- |
| `stats_site`     | 站点累计 PV（单行，`id = 1`），每次上报同步为 `stats_pages` 全表 `pv` 之和，不参与读取 |
| `stats_pages`    | 按路径累计 PV，供 `site_pv` / `page_pv` 聚合，`path_pv` 直接取对应行                   |
| `stats_visitors` | 访客表（一人一行），供 `visitor` / `site_uv` 聚合                                      |

首次访问时自动建表，无需手动初始化。
