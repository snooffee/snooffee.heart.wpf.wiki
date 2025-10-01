# 🥔Setup the .psl to run add-migration 

## 🍄db.ps1 save to the same directory with the .csproj and make sure only got one .csproj
```ps1
function run
{
   Write-Host "Updating db...";
   add-migration db -c appdbcontext
}
```

## 🍓 Implementation
- Open the Package Manager Console (before that remember to delete the Migration Folder)
- Run the following command one by one
   - PM> . .\Fw\db.ps1
   - PM> run