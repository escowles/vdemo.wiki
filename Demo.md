Command-line demo

```sh
# working with metadata
meta = Valkyrie.config.metadata_adapter

# creating objects
helmet = Helmet.new(title: "Winged Helm", creator: ["Alice", "Bob"])
saved_helmet = meta.persister.save(resource: helmet)

armor = Armor.new(title: "My Awesome Armor", member_ids: [saved_helmet.id])
saved_armor = meta.persister.save(resource: armor)

# updating with change sets
helmet_change_set = HelmetChangeSet.new(helmet)
helmet_change_set.validate({title: nil})
helmet_change_set.validate({title: "Extra Winged Helm"})
helmet_change_set.sync
updated_helmet = meta.persister.save(resource: helmet_change_set.resource)

# queries
meta.query_service.find_all
meta.query_service.find_all_of_model(model: Armor)
meta.query_service.find_by(id: saved_helmet.id)

# deleting objects
meta.persister.delete(resource: saved_armor)
meta.persister.delete(resource: saved_helmet)
meta.query_service.find_by(id: saved_armor.id)
meta.query_service.find_by(id: saved_helmet.id)

# working with files
store = Valkyrie.config.storage_adapter
tempfile = File.new(Rails.root.join("spec", "fixtures", "valkyrie.png"))
upload = ActionDispatch::Http::UploadedFile.new tempfile: tempfile, filename: 'valkyrie.png', type: 'image/png'
file = store.upload(file: upload, original_filename: "valkyrie.png", resource: updated_helmet)

# deleting files
store.delete(id: file.id)
```

## Questions

1. What's the difference between `helmet` and `save_helmet`, `armor` and `saved_armor`?
1. How is the change set similar to the model? Why?
1. What does `.sync` do?
1. How is `updated_helmet` different than `saved_helmet` or `helmet`
1. What limitations are there with querying?
1. Where is `file` located?
1. What happens to `tempfile`

