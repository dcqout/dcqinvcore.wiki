# 📦 Container Core System 📦

Container Core allows you deep containers customization using JSON files inside resource packs.

⚠️Instead of hardcoding layouts, containers, and textures, everything is defined in structured JSON files located inside your resource pack.

Below you can find the folder structure.<br>
Click the file you want to learn more about.<br>
If you're not sure where to start, begin with **textures.json.**<br>
You can understand how jsons work here: https://www.w3schools.com/whatis/whatis_json.asp

***

## Folder Structure Navigation:
All json files must be placed inside: <code>assets/dcqinv/map/<br> 
│<br>
├── <a href="https://github.com/dcqout/dcqinvcore/wiki/Textures">textures.json</a><br>
├── <a href="https://github.com/dcqout/dcqinvcore/wiki/Objects">objects.json</a><br>
├── <a href="https://github.com/dcqout/dcqinvcore/wiki/Containers">containers.json</a><br>
├── <a href="https://github.com/dcqout/dcqinvcore/wiki/Inventories">inventory.json</a><br>
│<br>
├── <a href="https://github.com/dcqout/dcqinvcore/wiki/Container">containers/</a><br>
└── <a href="https://github.com/dcqout/dcqinvcore/wiki/Inventory">inventory/</a><br></code>

***

## Getting started: (For any anyone)

After reading what each file does, to start making your own resource pack with Container Core, first download <a href="https://modrinth.com/resourcepack/vanilla-defaults">vanilla defaults</a><br>
Inside you will find `assets/dcqinv/map/containers/` with jsons for all containers in the vanilla game, you can edit any of them<br>
You will also find `assets/dcqinv/map/inventory/` with jsons for all inventory draw after the container, you can also edit any of them<br>
See <a href="https://github.com/dcqout/dcqinvcore/wiki/Container">containers/</a> and <a href="https://github.com/dcqout/dcqinvcore/wiki/Inventory">inventory/</a> to know more about creating.<br>
Inside **textures.json** you can define your own textures or change their size(Must be real size)<br>
Inside **containers.json** you define the key and the path for the container. (key must match in code key so do not change it)<br>
Inside **inventory.json** you define the key and the path for the inventory. (key must match in code key so do not change it)<br>
Inside **objects.json** you can see the available options for each object. (Do not change it, it may break the object code)<br>

***

## Getting started: (For Modders)

Get familiar with the folder structure and read <a href="https://github.com/dcqout/dcqinvcore/wiki/Creating-Containers">creating containers</a> and <a href="https://github.com/dcqout/dcqinvcore/wiki/Creating-Objects">creating objects</a>