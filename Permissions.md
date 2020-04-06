# Command permissions
| Permission | Command |
| ---------- | ------- |
| tokenmanager.use | /token |
| tokenmanager.use.balance.others | /token balance [username] |
| tokenmanager.use.send  | /token send |
| tokenmanager.use.shop    | /token [shop \| shops]  |
| tokenmanager.use.top | /token top |
| tokenmanager.use.sell | /token sell |
| tokenmanager.use.sell.all | /token sell all |
| tokenmanager.use.worth | /token worth |
| tokenmanager.use.worth.all | /token worth all |
| tokenmanager.admin | /tm |

# Other permissions
| Permission | Description |
| ---------- | ----------- |
| tokenmanager.use.shop.[shop name] | If a shop has `use-permission` enabled, this permission is required to access the shop. |
| tokenmanager.use.shop.[shop name]-[slot] | If a shop item has `use-permission` enabled, this permission is required to purchase the item. |
| tokenmanager.cancel.[shop name]-[slot] | Player with this permission will not be able to purchase item at slot in the given shop. |