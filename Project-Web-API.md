# Elden Ring API
Welcome to the Elden-Ring Web API! Our API was base on JSON-based API.

## Character
**Get all Character**
* Request `GET /api/character`
* Header `content-type : application/json`
* Response status code `200(OK)`
* Response body (Example)
```
{
 "character" : [
      {
        "id" : 1,
        "CharacterID" : "Mark",
        "Gender" : "Male",
        "Str" : 99,
        "Dex" : 99,
        "Int" : 99,
        "Fai" : 99,
        "Arc" : 99,
        "Weight" : 99.0,
        "owner_id: {
             "id" : 1,
             "WeaponType" : "Katana",
             "WeaponName" : "Moonveil",
                     "Str" : 99,
                     "Dex" : 99,
                     "Int" : 99,
                     "Fai" : 99,
                     "Arc" : 99,
                     "WeaponWeight" : 99.0,
                     "WeaponSkill" : "Slash"
         }
      },
     ....
     ]
}
```

**Get Character by ID**
* Request `GET /api/character/{id}`
* Header `content-type : application/json`
* Parameter `id(int) : id of the character`
* Response status code `200(OK)`
* Response body (Example Parameter = 2)
```
{
        "id" : 2,
        "CharacterID" : "Hello",
        "Gender" : "Female",
        "Str" : 99,
        "Dex" : 99,
        "Int" : 99,
        "Fai" : 99,
        "Arc" : 99,
        "Weight" : 99.0,
        "owner_id : None
}
```

**Get Character by CharacterID**
* Request `GET /api/character/{CharacterID}`
* Header `content-type : application/json`
* Parameter `CharacterID(str) : CharacterID of the character`
* Response status code `200(OK)`
* Response body (Example Parameter = "Mark")
```
{
        "id" : 2,
        "CharacterID" : "Mark",
        "Gender" : "Male",
        "Str" : 99,
        "Dex" : 99,
        "Int" : 99,
        "Fai" : 99,
        "Arc" : 99,
        "Weight" : 99.0,
        "owner_id: {
             "id" : 1,
             "WeaponType" : "Katana",
             "WeaponName" : "Moonveil",
                     "Str" : 99,
                     "Dex" : 99,
                     "Int" : 99,
                     "Fai" : 99,
                     "Arc" : 99,
                     "WeaponWeight" : 99.0,
                     "WeaponSkill" : "Slash"
         }
}
```

**Get Character by Weapon ID**
* Request `GET /api/character/{owner_id}`
* Header `content-type : application/json`
* Parameter `id(int) : id of the weapon that character hold`
* Response status code `200(OK)`
* Response body (Example Parameter = 1)
```
{
        "id" : 1,
        "CharacterID" : "Mark",
        "Gender" : "Male",
        "Str" : 99,
        "Dex" : 99,
        "Int" : 99,
        "Fai" : 99,
        "Arc" : 99,
        "Weight" : 99.0,
        "owner_id: {
             "id" : 1,
             "WeaponType" : "Katana",
             "WeaponName" : "Moonveil",
                     "Str" : 99,
                     "Dex" : 99,
                     "Int" : 99,
                     "Fai" : 99,
                     "Arc" : 99,
                     "WeaponWeight" : 99.0,
                     "WeaponSkill" : "Slash"
         }
}
```

**Add new Character**
* Request `POST /api/character/new`
* Header `content-type : application/json`
* Parameter    
`CharacterID(int) : CharacterID of the new character`   
            `Gender(str) : Select between Male or Female`   
            `owner_id(int)(optional) : if character want to hold weapon but it optional`
* Response status code `201(Created)`
* Response body `{"Add Character" : {CharacterID} to database}`

## Weapon
**Get all Weapon**
* Request `GET /api/Weapon`
* Header `content-type : application/json`
* Response status code `200(OK)`
* Response body (Example)
```
{
 "weapon" : [
        {
             "id" : 1,
             "WeaponType" : "Katana",
             "WeaponName" : "Moonveil",
                     "Str" : 99,
                     "Dex" : 99,
                     "Int" : 99,
                     "Fai" : 99,
                     "Arc" : 99,
                     "WeaponWeight" : 99.0,
                     "WeaponSkill" : "Slash"
         },
         ....
         ]
}
```

**Get Weapon by Weapon id**
* Request `GET /api/Weapon/{id}`
* Header `content-type : application/json`
* Parameter `id(int) : id of the weapon`
* Response status code `200(OK)`
* Response body (Example Parameter = 1)
```
{
    "id" : 1,
    "WeaponType" : "Katana",
    "WeaponName" : "Moonveil",
    "Str" : 99,
    "Dex" : 99,
    "Int" : 99,
    "Fai" : 99,
    "Arc" : 99,
    "WeaponWeight" : 99.0,
    "WeaponSkill" : "Slash"
}
```

**Get Weapon by Weapon type**
* Request `GET /api/Weapon/{WeaponType}`
* Header `content-type : application/json`
* Parameter `WeaponType(str) : Type of the weapon`
* Response status code `200(OK)`
* Response body (Example Parameter = "Katana")
```
{
 "weapon" : [
        {
             "id" : 1,
             "WeaponType" : "Katana",
             "WeaponName" : "Moonveil",
                     "Str" : 99,
                     "Dex" : 99,
                     "Int" : 99,
                     "Fai" : 99,
                     "Arc" : 99,
                     "WeaponWeight" : 99.0,
                     "WeaponSkill" : "Slash"
        },
        {
             "id" : 2,
             "WeaponType" : "Katana",
             "WeaponName" : "Uchiha",
                     "Str" : 99,
                     "Dex" : 99,
                     "Int" : 99,
                     "Fai" : 99,
                     "Arc" : 99,
                     "WeaponWeight" : 99.0,
                     "WeaponSkill" : "Slash"
         },
         ....
         ]
}
```

**Get Weapon by Weapon name**
* Request `GET /api/Weapon/{WeaponName}`
* Header `content-type : application/json`
* Parameter `WeaponName(str) : Name of the weapon`
* Response status code `200(OK)`
* Response body (Example Parameter = "Moonveil")
```
{
    "id" : 1,
    "WeaponType" : "Katana",
    "WeaponName" : "Moonveil",
    "Str" : 99,
    "Dex" : 99,
    "Int" : 99,
    "Fai" : 99,
    "Arc" : 99,
    "WeaponWeight" : 99.0,
    "WeaponSkill" : "Slash"
}
```

**Get Weapon by Weapon weight**
* Request `GET /api/Weapon/{WeaponWeight}`
* Header `content-type : application/json`
* Parameter `WeaponType(float) : weight of the weapon`
* Response status code `200(OK)`
* Response body (Example Parameter = 99.0)
```
{
 "weapon" : [
        {
             "id" : 1,
             "WeaponType" : "Katana",
             "WeaponName" : "Moonveil",
                     "Str" : 99,
                     "Dex" : 99,
                     "Int" : 99,
                     "Fai" : 99,
                     "Arc" : 99,
                     "WeaponWeight" : 99.0,
                     "WeaponSkill" : "Slash"
        },
        {
             "id" : 2,
             "WeaponType" : "Katana",
             "WeaponName" : "Uchiha",
                     "Str" : 99,
                     "Dex" : 99,
                     "Int" : 99,
                     "Fai" : 99,
                     "Arc" : 99,
                     "WeaponWeight" : 99.0,
                     "WeaponSkill" : "Slash"
         },
         ....
         ]
}
```

**Get Weapon by Weapon skill**
Some weapon may have the same skill as the other
* Request `GET /api/Weapon/{WeaponSkill}`
* Header `content-type : application/json`
* Parameter `WeaponSkill(str) : skill of the weapon`
* Response status code `200(OK)`
* Response body (Example Parameter = "Slash")
```
{
 "weapon" : [
        {
             "id" : 1,
             "WeaponType" : "Katana",
             "WeaponName" : "Moonveil",
                     "Str" : 99,
                     "Dex" : 99,
                     "Int" : 99,
                     "Fai" : 99,
                     "Arc" : 99,
                     "WeaponWeight" : 99.0,
                     "WeaponSkill" : "Slash"
        },
        {
             "id" : 2,
             "WeaponType" : "Katana",
             "WeaponName" : "Uchiha",
                     "Str" : 99,
                     "Dex" : 99,
                     "Int" : 99,
                     "Fai" : 99,
                     "Arc" : 99,
                     "WeaponWeight" : 99.0,
                     "WeaponSkill" : "Slash"
         },
         ....
         ]
}
```

**Add new Weapon**
* Request `POST /api/Weapon/new`
* Header `content-type : application/json`
* Parameter    
`WeaponType(str) : WeaponType of the new character`   
            `WeaponName(str) : Name of the new weapon`   
            `WeaponWeight(float) : Weight of the new weapon`
            `WeaponSkill(str) : Skill of the new weapon`
* Response status code `201(Created)`
* Response body `{"Add weapon" : {WeaponType}, {WeaponName} to database}`