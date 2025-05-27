### ✅ **Cosmos DB Emulator Tasks**

1. **Check if emulator is running:**

   ```bash
   tasklist | findstr Cosmos
   ```

   Lists running Cosmos emulator processes.

2. **Check which process uses port 8081:**

   ```bash
   netstat -aon | findstr :8081
   ```

   Checks if port 8081 is in use.

3. **Attempt to access emulator certificate (should return PEM):**

   ```bash
   curl -k https://localhost:8081/_explorer/emulator.pem
   ```

   Expected to return a certificate file, but returned `{"code":"NotFound"}` instead.

4. **Try to delete URL reservation (failed):**

   ```bash
   netsh http delete urlacl url=https://+:8081/
   ```

   Attempted to remove a reserved URL, failed because it wasn’t registered.

5. **Start Cosmos Emulator (headless):**

   ```bash
   "C:\Program Files\Azure Cosmos DB Emulator\Microsoft.Azure.Cosmos.Emulator.exe" /EnableRateLimiting /AllowNetworkAccess /NoUI
   ```

6. **Kill emulator processes manually:**

   ```bash
   taskkill /f /im Microsoft.Azure.Cosmos.Emulator.exe
   taskkill /f /im Microsoft.Azure.Cosmos.Management.exe
   taskkill /f /im Microsoft.Azure.Cosmos.Services.exe
   taskkill /f /im Microsoft.Azure.Cosmos.Gateway.exe
   ```

   Terminates emulator components (some didn’t exist or had already exited).

---

### ✅ **API & Access Tests**

1. **Test accessing Cosmos DB Emulator endpoint:**

   ```bash
   curl -k -X GET https://localhost:8081/dbs -H "x-ms-version: 2017-02-22"
   ```

   Returned:

   ```
   {"code":"Unauthorized","message":"Required Header authorization is missing."}
   ```

---

### ✅ **Error Handling**

* Encountered:

  ```
  InternalServerError 500: Service is currently unavailable
  ```

  This happened during data upload even though the container was successfully created.

---


### ✅ **Reset Data**

```cmd
rd /s /q "%LOCALAPPDATA%\CosmosDBEmulator"
```

* `rd`: Remove Directory.
* `/s`: Deletes all files and subdirectories in the specified directory.
* `/q`: Quiet mode, no confirmation prompt.
* `"%LOCALAPPDATA%\CosmosDBEmulator"`: Path to the local storage used by Cosmos DB Emulator (typically: `C:\Users\<username>\AppData\Local\CosmosDBEmulator`).

---

### ⚠️ Warning:

Running this will **delete all local emulator data**, including:

* Databases
* Collections
* Emulator configuration state

---

### ✅ Use this if:

* You want to fully reset the emulator.
* You’re getting unexplained internal server errors (500).
* You can't start the emulator even after restarting.

---

