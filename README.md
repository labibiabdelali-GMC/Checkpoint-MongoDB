# Checkpoint MongoDB – CRUD Operations

This checkpoint practises the basic MongoDB CRUD operations (Create, Read, Update, Delete) with the **mongosh** shell on a MongoDB Atlas cluster.

## Table of Contents

1. [Create the database `contact`](#1-create-the-database-contact)
2. [Create the collection `contactlist`](#2-create-the-collection-contactlist)
3. [Insert the documents](#3-insert-the-documents)
4. [Display all of the contacts list](#4-display-all-of-the-contacts-list)
5. [Display one person by ID](#5-display-one-person-by-id)
6. [Display contacts with age > 18](#6-display-contacts-with-age--18)
7. [Display contacts with age > 18 and name containing "ah"](#7-display-contacts-with-age--18-and-name-containing-ah)
8. [Change "Kefi Seif" to "Kefi Anis"](#8-change-kefi-seif-to-kefi-anis)
9. [Delete contacts aged under 5](#9-delete-contacts-aged-under-5)
10. [Display all of the contacts list (final)](#10-display-all-of-the-contacts-list-final)

---

## 1. Create the database `contact`

```js
use contact
```

![Create database](screenshots/01-create-database.png)

---

## 2. Create the collection `contactlist`

```js
db.createCollection("contactlist")
```

![Create collection](screenshots/02-create-collection.png)

---

## 3. Insert the documents

```js
db.contactlist.insertMany([
  { LastName: "Ben",    FirstName: "Moris",      Email: "ben@gmail.com",      age: 26 },
  { LastName: "Kefi",   FirstName: "Seif",       Email: "kefi@gmail.com",     age: 15 },
  { LastName: "Emilie", FirstName: "brouge",     Email: "emilie.b@gmail.com", age: 40 },
  { LastName: "Alex",   FirstName: "brown",      age: 4 },
  { LastName: "Denzel", FirstName: "Washington", age: 3 }
])
```

![Insert documents](screenshots/03-insert-documents.png)

---

## 4. Display all of the contacts list

```js
db.contactlist.find()
```

![Display all contacts](screenshots/04-display-all-contacts.png)

---

## 5. Display one person by ID

```js
db.contactlist.findOne({ _id: ObjectId("6adfabc46f7c2aeefa9f9a45") })
```

![Find one by ID](screenshots/05-find-one-by-id.png)

---

## 6. Display contacts with age > 18

```js
db.contactlist.find({ age: { $gt: 18 } })
```

![Age greater than 18](screenshots/06-age-greater-than-18.png)

---

## 7. Display contacts with age > 18 and name containing "ah"

```js
db.contactlist.find({
  age: { $gt: 18 },
  $or: [
    { FirstName: { $regex: "ah", $options: "i" } },
    { LastName:  { $regex: "ah", $options: "i" } }
  ]
})
```

> No result is returned because no contact older than 18 has "ah" in their first or last name.

![Age > 18 and name contains "ah"](screenshots/07-age-gt-18-name-contains-ah.png)

---

## 8. Change "Kefi Seif" to "Kefi Anis"

```js
db.contactlist.updateOne(
  { LastName: "Kefi", FirstName: "Seif" },
  { $set: { FirstName: "Anis" } }
)
```

![Update first name](screenshots/08-update-kefi-seif-to-anis.png)

---

## 9. Delete contacts aged under 5

```js
db.contactlist.deleteMany({ age: { $lt: 5 } })
```

![Delete age under 5](screenshots/09-delete-age-under-5.png)

---

## 10. Display all of the contacts list (final)

```js
db.contactlist.find()
```

![Final contacts list](screenshots/10-display-all-contacts-final.png)

---

## Operators used

| Operator / Method | Purpose |
|---|---|
| `use <db>` | Switch to (or create) a database |
| `createCollection()` | Create a collection |
| `insertMany()` | Insert several documents |
| `find()` / `findOne()` | Read documents |
| `$gt` / `$lt` | Greater than / less than |
| `$regex` + `$options: "i"` | Case-insensitive pattern match |
| `$or` | Match at least one condition |
| `updateOne()` + `$set` | Update a field of one document |
| `deleteMany()` | Delete every matching document |
