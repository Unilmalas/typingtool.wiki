# Welcome to the typingtool wiki!

Simple responsive typing tool for customers associated with accounts.

Objectives:
* Single-page, responsive
* Simple customer / account search with result lists to choose from
* Questions and answer buttons (based on question/answer database, point value for question)
* Questions answered for a customer are stored as a timestamped typing-event (to see type evolution)

Technology: MEAN-stack

Learned on this project:
* a bit more Bootstrap: inner and outer loops with ng-repeat, ng-init
* more complex Mongodb (linked docs, regex)
* more powerful search: a simple search field with some logic behind it (e.g. account allows for both name and zip-input)
* complex post with nested saves on Mongodb

Accounts/Customer loads:
* >mongodb &
* >mongo
* use typing
* show collections
* clear all records from collection: `db.[collection].remove({})`
* prepare .csv file (; to ,)
* `mongoimport --db typing --collection accts --type csv --headerline --file \...`
* `mongoexport --db typing -c accts -f _id,name,zip --type csv -o ...l\accts.csv` (for Fedora: `$ mongoexport --db typing -c accts -f _id,name,zip --csv -o accts.csv`)
* match accts to cust and enrich cust with ObjectID (on Fedora: has to be ObjectId and remove N/A-records, otherwise a BSON parsing error occurs)
* convert cust.csv to JSON (via csvtojson.html) (careful here: Fedora requires import of ObjectID WITHOUT "", Win with "" - turn on oid in csvtojson.html for Win)
* import cust.json to mongodb: `mongoimport  --db typing --collection custs --file \...` (maybe add `--jsonArray`), possibly add `--upsert` if updates are also required
* update (to add fields): `db.quests.update( {}, { $set: { module: "jak" }}, { upsert: false, multi: true })`(has to be done on accts too)
* update on admin user: `db.users.update( {username: "test"}, { $set: { admin: true }}, { upsert: false })`

* Mongo regex: e.g. find some questions: `db.quests.find({question: { $in: [/What./i]}})`
* Mongo insert questions:
`db.quests.insertOne(
  {
    module: "jak",
    type: "t",
    question: "What is the speed of...?",
    points: [0, 1, 2],
    answers: ["I dont know that.", "European or...?", "24 mph"]
  }
)`

Almost ready to deploy for test run. Full acct/cust db loaded (90 accounts, 600 customers), all looking good.

Installs for user auth:
* `$ npm install --save jwt-simple`
* `$ npm install --save lodash`
* `$ npm install --save bcrypt-nodejs`

Added e-mail registration confirmation. Additional installs:
* `$ npm install nodemailer`
* `$ npm install xoauth2 --save`

Fully deployed, stopped dev for now.