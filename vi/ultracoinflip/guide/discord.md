# Discord Webhook

UltraCoinFlip có thể tự động gửi kết quả, thông báo tạo game và sự kiện bot lên **kênh Discord** qua webhook. Mọi cài đặt nằm trong `plugins/UltraCoinFlip/webhook.yml`.

## Thiết lập

1. Trong Discord, vào kênh → **Chỉnh sửa kênh → Tích hợp → Webhooks → Tạo Webhook mới**.
2. Sao chép URL webhook.
3. Dán vào `webhook.yml`:

```yaml
enabled: true
url: "https://discord.com/api/webhooks/YOUR_WEBHOOK_ID/YOUR_WEBHOOK_TOKEN"
username: "UltraCoinFlip"   # tên hiện trên mọi tin nhắn, để trống để dùng tên mặc định của Discord
avatar: ""                  # URL ảnh, để trống để dùng avatar mặc định của Discord
min-amount: 0               # chỉ gửi game có tiền cược từ mức này trở lên
```

::: tip URL Discord được hỗ trợ
Tất cả biến thể URL Discord đều hoạt động: `discord.com`, `canary.discord.com`, `ptb.discord.com`, và `discordapp.com`.
:::

::: info Cập nhật từ 6.9.0 trở về trước
Các cài đặt này trước đây nằm ở mục `discord` trong `config.yml`. Lần khởi động đầu tiên với bản 6.10.0, plugin tự chuyển chúng sang `webhook.yml` và lưu file cũ thành `config-backup-<ngày giờ>.yml`.
:::

## Webhook kết quả game

Gửi embed Discord khi một trò chơi kết thúc. Kết quả được gửi khi `enabled` là `true`, dùng nội dung trong `game-result`:

```yaml
game-result:
  username: ""              # tên và avatar riêng cho tin này, để trống = dùng tên và avatar chung
  avatar: ""
  content: ""               # văn bản thường phía trên embed (để trống = chỉ gửi embed)
  embed:
    enabled: true
    title: "Coin Flip Result"
    description: ""
    color:                     # màu viền embed (RGB)
      r: 255
      g: 165
      b: 0
    thumbnail: ""              # URL ảnh, dùng được placeholder
    fields:
      - name: "Winner"
        value: "**%winner%**"
        inline: true
      - name: "Loser"
        value: "%loser%"
        inline: true
      - name: "Bet Amount"
        value: "%amount% %symbol%"
        inline: true
      - name: "Winnings"
        value: "**%taxed_amount% %symbol%**"
        inline: false
    footer:
      text: "UltraCoinFlip"
      icon: ""
    timestamp: true
```

| Placeholder | Mô tả |
|---|---|
| `%winner%` | Tên người thắng |
| `%loser%` | Tên người thua |
| `%amount%` | Số tiền cược (trước thuế) |
| `%taxed_amount%` | Số tiền người thắng nhận được (sau thuế) |
| `%currency%` | Tên hiển thị của loại tiền |
| `%symbol%` | Ký hiệu loại tiền |

Ván chơi với bot cũng được gửi khi `house.notifications.enabled` là `true` (mặc định). Tên bot được dùng cho `%winner%` hoặc `%loser%`, và `%taxed_amount%` bằng `0` khi bot thắng.

## Webhook tạo game

Gửi thông báo khi người chơi tạo game mới. Mặc định tính năng này tắt, dùng chung URL webhook và `min-amount`, và chỉ gửi khi `enabled` là `true`:

```yaml
game-created:
  enabled: true
  username: ""
  avatar: ""
  content: ""
  embed:
    enabled: true
    title: "New Coin Flip Created"
    description: ""
    color:
      r: 100
      g: 200
      b: 255
    thumbnail: ""
    fields:
      - name: "Player"
        value: "**%player%**"
        inline: true
      - name: "Amount"
        value: "%amount% %symbol%"
        inline: true
    footer:
      text: "UltraCoinFlip"
      icon: ""
    timestamp: true
```

Placeholder có sẵn: `%player%`, `%amount%`, `%currency%`, `%symbol%`. Ván chơi với bot không gửi thông báo này.

## Webhook sự kiện bot

Thông báo khi trò chơi bot tự động và boost bắt đầu hoặc kết thúc. Có bốn tin nhắn là `games-start`, `games-end`, `boost-start` và `boost-end`, mỗi tin có embed riêng và dùng chung một tên và avatar:

```yaml
bot-events:
  enabled: true
  username: "Bot Games"       # dùng cho cả bốn tin
  avatar: "https://example.com/bot.png"
  games-start:
    enabled: true               # false = chỉ bỏ qua tin này
    content: ""
    embed:
      enabled: true
      title: "Bot Games Are Live!"
      description: "The Bot takes every challenger at %amount%%symbol% for the next %duration% minutes."
      color:
        r: 255
        g: 193
        b: 7
      thumbnail: ""
      fields: []
      footer:
        text: "UltraCoinFlip"
        icon: ""
      timestamp: true
```

| Tin nhắn | Placeholder |
|---|---|
| `games-start` | `%duration%`, `%amount%`, `%symbol%` |
| `boost-start` | `%duration%`, `%multiplier%` |
| `games-end`, `boost-end` | không có |

Lịch sự kiện được cài ở mục `bot-events` trong `config.yml`. `min-amount` không áp dụng cho các tin này.

## Hỗ trợ PlaceholderAPI

Nội dung webhook (content, title, description, fields và footer) hỗ trợ **PlaceholderAPI placeholder**. Trong tin nhắn kết quả, placeholder được lấy theo người thắng; trong tin nhắn tạo game, theo người tạo game. Tin sự kiện bot không gắn với người chơi nào nên không dùng được placeholder của PlaceholderAPI. Ví dụ hiển thị rank:

```yaml
description: "%luckperms_prefix% **%winner%** thắng %taxed_amount% %symbol%!"
```

Mã màu Minecraft (`&b`, màu hex và thẻ MiniMessage) được xóa trước khi gửi, nên prefix hiển thị dạng chữ thường trên Discord.

## Nội dung được gửi

Với embed mặc định, mỗi tin nhắn kết quả bao gồm:
- Tên người thắng và người thua
- Số tiền cược và ký hiệu loại tiền
- Tiền thắng sau thuế
- Thời gian

## Lệnh kiểm tra

Kiểm tra webhook hoạt động mà không cần game thật:

```
/cf webhook test
```

Lệnh này kiểm tra webhook đã bật và URL hợp lệ, gửi một embed thử cố định tới webhook, rồi báo trong chat là thành công hay lỗi. Yêu cầu quyền `ultracoinflip.admin` và dùng được cả từ console.

## Lọc thông báo

Dùng `min-amount` để chỉ gửi các trò chơi lớn, tránh spam kênh Discord. Giá trị này áp dụng cho cả tin nhắn kết quả và tin nhắn tạo game.

::: warning
Không chia sẻ URL webhook công khai — bất kỳ ai có URL đó đều có thể đăng lên kênh của bạn. Chỉ để URL trong `webhook.yml`.
:::
