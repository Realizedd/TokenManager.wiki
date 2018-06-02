# TokenManager Wiki
Welcome to the wiki of TokenManager. For more information, check the navigation bar on the right.

### Frequently Asked Questions

***
**Q. How do I show my token balance in FeatherBoard or any other Maximvdw's plugins?**

A. See [Placeholders](https://github.com/RealizedMC/TokenManager/wiki/Placeholders).
***

**Q. How do I show my token balance in DeluxeChat or any other Clip's plugins?**

A. See [Placeholders](https://github.com/RealizedMC/TokenManager/wiki/Placeholders).
***

**Q. Can I make an item only purchasable once?**

A. Yes, you can. Follow the steps below.

1. Set 'use-permission: true' for the item.
```yaml
items:
  '1':
    displayed: 373:16421 1 name:&dSPlash_Potion_of_Healing
    cost: 5
    commands:
      - 'give %player% 373:16421 1 name:&dSplash_Potion_of_Healing'
    use-permission: true
```
2. Add `tokenmanager.use.[shop name]-[slot id]` to your default group's permissions.
```yaml
permissions:
- tokenmanager.use.testshop-1
```
3. Add `-tokenmanager.use.[shop name]-[slot id]` to 'commands'. In the example, **PermissionsEx** is used.
```yaml
commands:
  - 'pex user %player% add -tokenmanager.use.testshop-1'
```
Done! When player purchases the item, their permission to purchase the item will be negated.
