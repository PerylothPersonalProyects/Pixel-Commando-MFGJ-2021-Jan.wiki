Para crear una nueva arma se deben realizar los siguientes pasos:

- Crear un objeto con un script que herede de Gun por ejemplo AssaultRifle (Colocarle las respectivas configuraciones explicadas en: [WeaponClass](https://github.com/todosenlaweb/Pixel-Commando-MFGJ-2021-Jan/wiki/Weapon's-Class))
- Colocar este objeto como un prefab en la ruta de (Assets/Prefabs/FactoryGuns)
- En el ScriptableObject "Guns Configurations" ubicado en la ruta anterior en el arreglo dentro de el agregar el nuevo prefab
- En la escena el objeto colocado, debe tener el componente "GunsReferenceForEquip" agregado a el, debe tener el id del que será la arma que se va a equipar.


El refactor incluye las siguientes características:
* Equipamiento de armas de forma mas sencilla
* Cuando se equipa un arma igual al anterior, las balas restantes se adicionan