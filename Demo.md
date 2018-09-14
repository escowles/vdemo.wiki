Command-line demo

```sh
# working with metadata
meta = Valkyrie.config.metadata_adapter

## creating objects
helmet = Helmet.new(title: "Winged Helm", creator: ["Alice", "Bob"])
saved_helmet = meta.persister.save(resource: helmet)

armor = Armor.new(title: "My Awesome Armor", member_ids: [saved_helmet.id])
saved_armor = meta.persister.save(resource: armor)

# loading objects

# queries

...

# deleting objects
meta.persister.delete(resource: armor)
meta.persister.delete(resource: helmet)

# working with files
store = Valkyrie.config.storage_adapter
```