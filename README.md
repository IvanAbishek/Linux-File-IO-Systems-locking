# Linux-File-IO-Systems-locking
Ex07-Linux File-IO Systems-locking
# AIM:
To Write a C program that illustrates files copying and locking

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux IO Systems locking

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## 1.To Write a C program that illustrates files copying 
```

#include <stdio.h>

int main() {
    FILE *src, *dest;
    char ch;

    src = fopen("source.txt", "r");
    dest = fopen("destination.txt", "w");

    if (src == NULL || dest == NULL) {
        printf("Error opening file!");
        return 1;
    }

    while ((ch = fgetc(src)) != EOF) {
        fputc(ch, dest);
    }

    printf("File copied successfully!");

    fclose(src);
    fclose(dest);

    return 0;
}

```




## 2.To Write a C program that illustrates files locking

```
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main() {
    int fd;
    struct flock lock;

    fd = open("test.txt", O_RDWR | O_CREAT, 0644);

    if (fd == -1) {
        printf("Error opening file!\n");
        return 1;
    }

    lock.l_type = F_WRLCK;
    lock.l_whence = SEEK_SET;
    lock.l_start = 0;
    lock.l_len = 0;
    lock.l_pid = getpid();

    if (fcntl(fd, F_SETLK, &lock) == -1) {
        printf("Unable to lock file!\n");
        close(fd);
        return 1;
    }

    printf("File locked successfully!\n");

    printf("Press Enter to unlock the file...");
    getchar();

    lock.l_type = F_UNLCK;
    fcntl(fd, F_SETLK, &lock);

    printf("\nFile unlocked successfully!\n");

    close(fd);
    return 0;
}
```


## OUTPUT
```
┌──(kali㉿IvanAbishek)-[~/212225100017]
└─$ echo "Hello, this is a file copying program." > source.txt
                                                                                     
┌──(kali㉿IvanAbishek)-[~/212225100017]
└─$ gcc py1.c -o copy
                                                                                     
┌──(kali㉿IvanAbishek)-[~/212225100017]
└─$ ./copy
File copied successfully!                                                                                     
┌──(kali㉿IvanAbishek)-[~/212225100017]
└─$ cat destination.txt
Hello, this is a file copying program.
```
```
┌──(kali㉿IvanAbishek)-[~/212225100017]
└─$ nano py2.c
                                                                                     
┌──(kali㉿IvanAbishek)-[~/212225100017]
└─$ gcc py2.c -o lock
./lock
File locked successfully!
Press Enter to unlock the file...     

File unlocked successfully!
```




# RESULT:
The programs are executed successfully.
