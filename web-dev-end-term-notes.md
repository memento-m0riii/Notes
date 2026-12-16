# Web Dev End Term Notes

1. CRUD (MongoDB + Express + Node, MVC) **(most important)**
2. API handling and routes
3. JWT, authentication vs authorization
4. Hashing, bcrypt, access and refresh tokens
5. Protected routes and middleware
6. Role based authentication (admin / user)
7. REST API with database
8. Mongoose, schema, aggregation pipeline

Install once:

```bash
npm init -y
npm install express mongoose bcrypt jsonwebtoken cookie-parser dotenv
```

---

## 1. CRUD with MongoDB, Express, Node (MVC)

**CRUD** = Create, Read, Update, Delete.

| Operation | Method | Route | Mongoose | Success |
|---|---|---|---|---|
| Create | POST | /students | create() | 201 |
| Read all | GET | /students | find() | 200 |
| Read one | GET | /students/:id | findById() | 200 |
| Update | PUT | /students/:id | findByIdAndUpdate() | 200 |
| Delete | DELETE | /students/:id | findByIdAndDelete() | 200 |

**MVC:** Model = data and schema. View = what the user sees (JSON here). Controller = logic. Routes connect URLs to controllers.

```
Client → Route → Controller → Model → MongoDB
Client ← JSON (View) ← Controller ← Model
```

```
project/
  models/Student.js
  controllers/studentController.js
  routes/studentRoutes.js
  server.js
```

**models/Student.js**

```javascript
const mongoose = require("mongoose");

const studentSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true, unique: true },
  age: Number,
  course: String
}, { timestamps: true });

module.exports = mongoose.model("Student", studentSchema);
```

**controllers/studentController.js**

```javascript
const Student = require("../models/Student");

exports.createStudent = async (req, res) => {
  try {
    const student = await Student.create(req.body);
    res.status(201).json(student);
  } catch (err) {
    res.status(400).json({ message: err.message });
  }
};

exports.getStudents = async (req, res) => {
  try {
    res.json(await Student.find());
  } catch (err) {
    res.status(500).json({ message: err.message });
  }
};

exports.getStudent = async (req, res) => {
  try {
    const student = await Student.findById(req.params.id);
    if (!student) return res.status(404).json({ message: "Not found" });
    res.json(student);
  } catch (err) {
    res.status(400).json({ message: err.message });
  }
};

exports.updateStudent = async (req, res) => {
  try {
    const student = await Student.findByIdAndUpdate(
      req.params.id,
      req.body,
      { returnDocument: "after", runValidators: true }
    );
    if (!student) return res.status(404).json({ message: "Not found" });
    res.json(student);
  } catch (err) {
    res.status(400).json({ message: err.message });
  }
};

exports.deleteStudent = async (req, res) => {
  try {
    const student = await Student.findByIdAndDelete(req.params.id);
    if (!student) return res.status(404).json({ message: "Not found" });
    res.json({ message: "Deleted" });
  } catch (err) {
    res.status(400).json({ message: err.message });
  }
};
```

**routes/studentRoutes.js**

```javascript
const express = require("express");
const router = express.Router();
const c = require("../controllers/studentController");

router.post("/", c.createStudent);
router.get("/", c.getStudents);
router.get("/:id", c.getStudent);
router.put("/:id", c.updateStudent);
router.delete("/:id", c.deleteStudent);

module.exports = router;
```

**server.js**

```javascript
const express = require("express");
const mongoose = require("mongoose");

const app = express();
app.use(express.json());

mongoose.connect("mongodb://127.0.0.1:27017/college")
  .then(() => console.log("MongoDB connected"))
  .catch(err => console.log(err));

app.use("/students", require("./routes/studentRoutes"));

app.listen(3000, () => console.log("Server on port 3000"));
```

---

## 2. API handling and routes

**API** = a set of endpoints through which a client talks to a server.
**Route** = method + path + handler: `app.METHOD(path, handler)`.
**Static route:** fixed path (/about). **Dynamic route:** variable part (/users/:id).

| Source | Example | Use |
|---|---|---|
| req.params | /users/5 | identify one item |
| req.query | /search?name=ram | filter, search |
| req.body | JSON in POST/PUT | send data |

```javascript
const express = require("express");
const app = express();
app.use(express.json());

app.get("/", (req, res) => res.send("<h1>Home Page</h1>"));
app.get("/about", (req, res) => res.send("About Page"));
app.get("/contact", (req, res) => res.send("Contact Page"));

app.get("/users/:id", (req, res) => res.json({ id: req.params.id }));
app.get("/search", (req, res) => res.json({ name: req.query.name }));
app.post("/users", (req, res) => res.status(201).json(req.body));

// 404: keep last
app.use((req, res) => res.status(404).send("Page not found"));

app.listen(3000);
```

**Status codes:** 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 500 Server Error.

---

## 3. JWT, authentication vs authorization

| Point | Authentication | Authorization |
|---|---|---|
| Question | Who are you? | What can you access? |
| Happens | first | after authentication |
| Uses | password, OTP | roles, permissions |
| Fail code | 401 | 403 |
| Example | login | only admin can delete |

**JWT (JSON Web Token)** = a signed token carrying user data. Format: `header.payload.signature`.

- **Header:** algorithm and type.
- **Payload:** data such as id, role, expiry. It is only encoded, so never store passwords in it.
- **Signature:** detects tampering.

```
Login → server signs JWT → client stores it
Client sends "Authorization: Bearer <token>" → server verifies → response
```

```javascript
const jwt = require("jsonwebtoken");

// create
const token = jwt.sign(
  { id: user._id, role: user.role },
  process.env.ACCESS_SECRET,
  { expiresIn: "15m" }
);

// verify (throws if invalid or expired)
const data = jwt.verify(token, process.env.ACCESS_SECRET);
```

---

## 4. Hashing, bcrypt, access and refresh tokens

**Hashing** = converting a password into a fixed, one-way string.
**bcrypt** = a slow password hashing algorithm that adds a random **salt**, so equal passwords get different hashes. **Salt rounds** (10) set the cost.

```javascript
const hashed = await bcrypt.hash(password, 10);
const isMatch = await bcrypt.compare(password, hashed);
```

| Point | Access token | Refresh token |
|---|---|---|
| Purpose | access APIs | get new access token |
| Life | 15 min | 7 days |
| Sent | every request | only to /refresh |
| Stored | client memory | httpOnly cookie + database |

**.env**

```
ACCESS_SECRET=my_access_secret_key
REFRESH_SECRET=my_refresh_secret_key
```

**models/User.js**

```javascript
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
  name: String,
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true },
  role: { type: String, enum: ["user", "admin"], default: "user" },
  refreshToken: String
});

module.exports = mongoose.model("User", userSchema);
```

**routes/auth.js**

```javascript
const express = require("express");
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");
const User = require("../models/User");
const router = express.Router();

const makeAccess = user => jwt.sign(
  { id: user._id, role: user.role },
  process.env.ACCESS_SECRET,
  { expiresIn: "15m" }
);

router.post("/register", async (req, res) => {
  const { name, email, password } = req.body;
  if (await User.findOne({ email }))
    return res.status(400).json({ message: "User exists" });

  const hashed = await bcrypt.hash(password, 10);
  await User.create({ name, email, password: hashed });
  res.status(201).json({ message: "Registered" });
});

router.post("/login", async (req, res) => {
  const { email, password } = req.body;
  const user = await User.findOne({ email });
  if (!user || !(await bcrypt.compare(password, user.password)))
    return res.status(401).json({ message: "Invalid credentials" });

  const refreshToken = jwt.sign(
    { id: user._id },
    process.env.REFRESH_SECRET,
    { expiresIn: "7d" }
  );
  user.refreshToken = refreshToken;
  await user.save();

  res.cookie("refreshToken", refreshToken, { httpOnly: true });
  res.json({ accessToken: makeAccess(user) });
});

router.post("/refresh", async (req, res) => {
  const token = req.cookies.refreshToken;
  if (!token) return res.status(401).json({ message: "No token" });

  try {
    const data = jwt.verify(token, process.env.REFRESH_SECRET);
    const user = await User.findById(data.id);
    if (!user || user.refreshToken !== token)
      return res.status(403).json({ message: "Invalid token" });
    res.json({ accessToken: makeAccess(user) });
  } catch (err) {
    res.status(403).json({ message: "Expired or invalid" });
  }
});

router.post("/logout", async (req, res) => {
  const token = req.cookies.refreshToken;
  if (token)
    await User.updateOne({ refreshToken: token }, { $unset: { refreshToken: 1 } });
  res.clearCookie("refreshToken");
  res.json({ message: "Logged out" });
});

module.exports = router;
```

**Add to server.js**

```javascript
require("dotenv").config();               // top of file
const cookieParser = require("cookie-parser");

app.use(cookieParser());                  // after express.json()
app.use("/auth", require("./routes/auth"));
```

---

## 5. Protected routes and middleware

**Middleware** = a function that runs between the request and the final handler. It gets `req, res, next`, and either ends the response or calls `next()`.

**Types:** application level, router level, built-in (express.json), third party (cookie-parser), error handling (4 arguments).

**Protected route** = only a user with a valid token can access it.

```
Request → verifyToken → Handler → Response
              ↓ 401
```

**middleware/auth.js**

```javascript
const jwt = require("jsonwebtoken");

const verifyToken = (req, res, next) => {
  const header = req.headers.authorization;
  if (!header || !header.startsWith("Bearer "))
    return res.status(401).json({ message: "No token" });

  try {
    req.user = jwt.verify(header.split(" ")[1], process.env.ACCESS_SECRET);
    next();
  } catch (err) {
    res.status(401).json({ message: "Invalid or expired token" });
  }
};

module.exports = { verifyToken };
```

**Use it**

```javascript
const { verifyToken } = require("./middleware/auth");

app.get("/profile", verifyToken, (req, res) => res.json(req.user));
```

**Logger and error middleware**

```javascript
app.use((req, res, next) => {
  console.log(req.method, req.url);
  next();
});

// after all routes
app.use((err, req, res, next) => {
  res.status(500).json({ message: err.message });
});
```

---

## 6. Role based authentication (admin / user)

**RBAC (Role Based Access Control)** = permissions are given according to the user's role.

| Action | user | admin |
|---|---|---|
| View own profile | yes | yes |
| View all users | no | yes |
| Delete a user | no | yes |

```
Request → verifyToken → authorizeRoles("admin") → Handler
              ↓ 401             ↓ 403
```

The role is saved in the User schema (section 4) and put inside the JWT at login.

**Add to middleware/auth.js**

```javascript
const authorizeRoles = (...roles) => (req, res, next) => {
  if (!roles.includes(req.user.role))
    return res.status(403).json({ message: "Access denied" });
  next();
};

module.exports = { verifyToken, authorizeRoles };
```

**routes/adminRoutes.js**

```javascript
const express = require("express");
const User = require("../models/User");
const { verifyToken, authorizeRoles } = require("../middleware/auth");
const router = express.Router();

router.use(verifyToken, authorizeRoles("admin"));

router.get("/users", async (req, res) => {
  res.json(await User.find().select("-password -refreshToken"));
});

router.delete("/users/:id", async (req, res) => {
  await User.findByIdAndDelete(req.params.id);
  res.json({ message: "User deleted" });
});

module.exports = router;
```

In server.js: `app.use("/admin", require("./routes/adminRoutes"));`

To make an admin, change that user's role to "admin" directly in the database. Never accept the role from the register form.

---

## 7. REST API with database

**REST (Representational State Transfer)** = an API style where data is a resource with a URL, worked on using HTTP methods.

**Principles:** client-server, stateless, cacheable, uniform interface, layered system.

**PUT vs PATCH:** PUT replaces the whole resource, PATCH changes some fields.

Short single-file version (use section 1 if the question says MVC):

```javascript
const express = require("express");
const mongoose = require("mongoose");
const app = express();
app.use(express.json());

mongoose.connect("mongodb://127.0.0.1:27017/shop");

const Product = mongoose.model("Product", new mongoose.Schema({
  title: { type: String, required: true },
  price: Number
}));

app.post("/products", async (req, res) => {
  res.status(201).json(await Product.create(req.body));
});
app.get("/products", async (req, res) => {
  res.json(await Product.find());
});
app.patch("/products/:id", async (req, res) => {
  res.json(await Product.findByIdAndUpdate(
    req.params.id, req.body, { returnDocument: "after" }
  ));
});
app.delete("/products/:id", async (req, res) => {
  await Product.findByIdAndDelete(req.params.id);
  res.json({ message: "Deleted" });
});

app.listen(3000);
```

---

## 8. Mongoose, schema, aggregation pipeline

**MongoDB** = NoSQL database storing JSON-like documents in collections.
**Mongoose** = ODM library adding schemas, validation and models.
**Schema** = structure and rules of a document. **Model** = built from a schema, used to query.

| Option | Meaning |
|---|---|
| required | must exist |
| unique | creates a unique index |
| default | value if none given |
| enum | only listed values |
| min, max | number limits |
| ref | link to another model (populate) |

```javascript
const orderSchema = new mongoose.Schema({
  customer: { type: mongoose.Schema.Types.ObjectId, ref: "User" },
  city: { type: String, required: true, trim: true },
  amount: { type: Number, required: true, min: 1 },
  status: { type: String, enum: ["pending", "paid"], default: "pending" }
}, { timestamps: true });

const Order = mongoose.model("Order", orderSchema);
```

**Aggregation pipeline** = documents pass through stages, each stage's output feeding the next.

```
Documents → $match → $group → $sort → $limit → Result
```

| Stage | Does | SQL |
|---|---|---|
| $match | filter | WHERE |
| $group | group and calculate | GROUP BY |
| $sort | order | ORDER BY |
| $project | pick fields | SELECT |
| $limit / $skip | pagination | LIMIT / OFFSET |
| $lookup | join collections | JOIN |
| $unwind | split an array | none |

**Example:** top 3 cities by paid sales.

```javascript
const result = await Order.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$city", totalSales: { $sum: "$amount" } } },
  { $sort: { totalSales: -1 } },
  { $limit: 3 }
]);
```

**Accumulators:** $sum, $avg, $min, $max, $push.
