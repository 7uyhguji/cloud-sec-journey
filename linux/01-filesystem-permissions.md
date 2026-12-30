# Linux Folder System

- / : root directory.
- /home/suhani : Ismein tumhari apni files, notes, scripts rehti hain. Linux mein iska      shortcut hai ~ (tilde).
- /etc: saari setting/config files hoti hain (jaise SSH ki settings, passwords/users ki list).
- /var/log: Server pe kisne kab login kiya, kahan error aaya—sab yahan likha hota hai. Security walon ka sabse favorite folder!
- /tmp:Koi bhi yahan apna temporary saaman rakh sakta hai aur kaam khatam hone par yeh apne aap saaf ho jata hai.

# 2. Permissions (-rwxr-x---) ko Read Kaise Karein?

-rwxr-x---   1   suhani   devops   120   Dec 30   script.sh

iska kya mtlb ?

1. Type,-,"Pehla character batata hai ki yeh kya hai: - = normal file, d = folder (directory)"
2. Owner (u),rwx,File ka maaliq (suhani) kya kar sakta hai
3. Group (g),r-x,Is file ke group (devops) ke log kya kar sakte hain
4. Others (o),---,Baaki duniya (koi aur user) kya kar sakta hai.

# r (Read)

w (Write)

x (Execute): Chala sakte ho (agar koi program/script hai toh run kar sakte ho).

- (Dash): No permission.

## 3. chmod — Permissions Badalna
r = 4; w = 2; x = 1; - = 0

# EXAMPLES :
chmod 600 secret.txt  
//Owner = 6 (rw-); Group = 0 (---); Others = 0 (---)    

chmod 755 run.sh

//Owner = 7 (rwx); Group = 5 (r-x); Others = 5 (r-x)

## 4. ` chown `: File ka owner badalna.

Syntax:
chown owner:group file_name

EXAMPLES :
#chown suhani:suhani notes.md               # File ka owner aur group dono suhani kar dega.

#chown :devops app.py                       # Colon (:) se pehle khali chhoda, toh sirf group devops hoga; owner wahi rahega.

#chown -R suhani:suhani project_folder/     # -R (recursive) lagane se folder ke andar ki saari files aur sub-folders ka owner/group ek saath badal                                               jata hai.

## 5. Special Bits Permissions
// ye normal rwx se aage ka kaam sambhalte h.


