Box の各機能を使用するための権限

## デフォルトで有効 (`box.default`)

- `box.command` - `/box`
  - `box.command.deposit` - `/box deposit`
  - `box.command.give` -  `/box give`
  - `box.command.withdraw` -  `/box withdraw`
  - `box.command.iteminfo` - `/box iteminfo`
  - `box.command.autostore` - `/box autostore`
  - `box.command.craft` - `/box craft`
  - `box.command.gui` - `/box gui`
  - `box.command.stick` - `/box stick`
- `box.autostore` - 自動収納機能の権限
- `box.stick` - Box Stick を使用する権限
  - `box.stick.menu` - 右クリックでメニューを開く権限
  - `box.stick.block` - ブロック消費時に補充する権限
  - `box.stick.food` - アイテム消費後に補充する権限
  - `box.stick.tool` - ツールを壊した時に補充する権限
  - `box.stick.arrow` - 弓で矢を発射したときに補充する権限
  - `box.stick.egg` - 卵を投げた後に補充する権限
  - `box.stick.enderpearl` - エンダーパールを投げた後に補充する権限
  - `box.stick.firework` - 花火を発射した時に補充する権限
  - `box.stick.snowball` - 雪玉を投げた後に補充する権限
  - `box.stick.expbottle` - 経験値瓶を投げた後に補充する権限
  - `box.stick.potion` - ポーションを投げた後に補充する権限

## 管理者向け権限 (`box.admin`)

- `box.admin.command` - `/boxadmin`
  - `box.admin.command.infinity` - `/boxadmin infinity`
  - `box.admin.command.register` -  `/boxadmin register`
  - `box.admin.command.reload` -  `/boxadmin reload`
  - `box.admin.command.rename` - `/boxadmin rename`
  - `box.admin.command.give` - `/boxadmin give`
  - `box.admin.command.set` - `/boxadmin set`
  - `box.admin.command.take` -  `/boxadmin take`
  - `box.admin.command.version` - `/boxadmin version`
- `box.admin.ignore-disabled-world` - 無効化設定になっているワールドでも Box を使えるようにする権限
