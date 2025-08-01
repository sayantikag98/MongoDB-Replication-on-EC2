
# MongoDB Replica Set Setup on AWS EC2

This guide explains how to set up a **MongoDB replica set** using **3 Ubuntu-based AWS EC2 instances** — 1 primary and 2 secondaries.

---

## Steps

### 1. Launch EC2 Instances
- Create **3 Ubuntu EC2 instances** (t2.micro is fine for testing).
- Assign them to the **same VPC** for internal communication.
- **Label them:**  
  - `EC2-1` → Primary  
  - `EC2-2` → Secondary 1  
  - `EC2-3` → Secondary 2  

---

### 2. Configure Security Groups
- Edit the security group of all 3 instances:  
  - **Port:** `27017` (MongoDB default).  
  - **Source:**  
    - **Option 1:** Your **VPC CIDR** (e.g., `10.0.0.0/16`) for internal node-to-node communication.  
    - **Option 2 (Optional):** Your **current public IP** if you want to connect from your local machine.  

---

### 3. Install MongoDB on All Instances
SSH into each instance:
```bash
ssh -i key.pem ubuntu@<EC2-public-ip>
```

Follow [MongoDB’s official guide](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/) to install as below given steps may change:

```bash
sudo apt-get install gnupg curl
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg \
   --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
```

Enable & start MongoDB:
```bash
sudo systemctl enable mongod
sudo systemctl start mongod
```

---

### 4. Configure MongoDB for Replication
On **each instance**, edit the MongoDB configuration:
```bash
sudo nano /etc/mongod.conf
```

Update:
```yaml
net:
  bindIp: 0.0.0.0   # Allow access from other nodes & (optionally) your Mac
replication:
  replSetName: "rs0"
```

Restart MongoDB:
```bash
sudo systemctl restart mongod
```

---

### 5. Initialize the Replica Set
On the **primary node (EC2-1)**:
```bash
mongosh
```

Either initialize with all members:
```js
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "<EC2-1-private-ip>:27017" },
    { _id: 1, host: "<EC2-2-private-ip>:27017" },
    { _id: 2, host: "<EC2-3-private-ip>:27017" }
  ]
})
```

Or initialize with just the primary:
```js
rs.initiate()
```
Then add the other members:
```js
rs.add("<EC2-2-private-ip>:27017")
rs.add("<EC2-3-private-ip>:27017")
```

Check status:
```js
rs.status()
```
You should see **1 PRIMARY** and **2 SECONDARY** nodes.

---

### 6. Test Replication
On the **primary**:
```js
use dummy
db.dummy.insertOne({ text: "hello" })
db.dummy.find()
```

On any **secondary**:
```js
use dummy
db.dummy.find()
```
You should see the same document replicated across nodes.

---

## Verification
- `rs.status()` → Confirms replication state.  
- **Failover Test (Optional):** Stop MongoDB on the primary:
  ```bash
  sudo systemctl stop mongod
  ```
  Check `rs.status()` — one of the secondaries should become **PRIMARY** within ~10–15 seconds.

---

### Optional Hardening
- **Enable authentication** in `/etc/mongod.conf`:
```yaml
security:
  authorization: enabled
```
- **Create an admin user**:
```js
use admin
db.createUser({ user: "admin", pwd: "StrongPassword123!", roles: ["root"] })
```
- Restart MongoDB.

---

This setup provides a **basic MongoDB replica set** across 3 AWS EC2 instances for high availability and redundancy.
