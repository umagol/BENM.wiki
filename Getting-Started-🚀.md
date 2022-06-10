This page is an overview of the BENM Installation and related resources.

## How to install

### Using npm or npx (recommended)

1.  create a BENM app with the npm command. Change "myproject" to your project name.

```bash
 npx  create-benm-app myproject
```
or
```bash
 npm init benm-app myproject
```

### Using Git

1.  Clone the project from github. Change "myproject" to your project name.

```bash
git clone https://github.com/umagol/NodeJs-ExpressJS-MongoDB-Boilerplate.git ./myproject
```

### Using manual download ZIP

1.  Download the repository
2.  Uncompress to your desired directory

**Note**: Remove all unwanted files and folders.

### Install npm dependencies after installing (Git or manual download)

```bash
cd myproject
npm install
```

### Setting up environments  (Git or manual download)

1.  You will find a file named `.env.example` on the project's root directory.
2.  Create a new file by copying and pasting the file and then renaming it to just `.env`
    ```bash
    cp .env.example .env
    ```
3.  The file `.env` is already ignored, so you never commit your credentials.
4.  Change the values of the file to your environment. Helpful comments were added to the `.env.example` file to understand the constants.


Happy Hacking 🚀