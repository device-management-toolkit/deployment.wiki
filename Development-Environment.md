# IDE (VSCode)

Our team prefers to use [Visual Studio Code](https://code.visualstudio.com/) for our IDE as it is one of the most versatile, configurable and free editors out there. Here's a list of extensions that are recommended for the development experience with the toolkit.

## Recommended Extensions
Copy and paste these ids into the extensions search in VSCode and Install:

- ms-azuretools.vscode-docker (for working with Docker)
- angular.ng-template (for working with our Sample-Web-UI)
- streetsidesoftware.code-spell-checker (For ensuring we catch mispelled (<--see what I did there) things in our code0
- dbaeumer.vscode-eslint (For highlight, and enforcing our coding style -- we use standardjs rules https://standardjs.com/#why-should-i-use-javascript-standard-style)
- github.vscode-pull-request-github (This helps make code reviews a little easier)
- eamodio.gitlens (Helps to see who did what, you know, to work with the right people when things break :D ) 
- golang.go ( For go development -- make sure you install all the go related tools! )
- orta.vscode-jest ( Helps for running our Jest based tests)
- ms-vsliveshare.vsliveshare (We use liveshare for peer programming. For those real sticky situations, the ones were it takes 30 minutes to get to where it breaks again and you need a second pair of eyes)
- equinusocio.vsc-material-theme (To make the editor look good)
- pkief.material-icon-theme (To make the icons look good too)
- adamhartford.vscode-base64 (For converting text back and forth to base64 since we do that a lot)
- redhat.vscode-yaml ('Cuz YAML whitespace can be a pain)

## Debugging 
### Typescript/NodeJS
Here is a sample `launch.json` file for MPS that goes in a .vscode folder at the root of each project. This is from a Windows machine, Linux may require the paths to be changed:
``` json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "node",
            "request": "launch",
            "name": "Launch Program",
            "env": {
                "MPS_LOG_LEVEL": "silly"
            },
            "skipFiles": [
                "<node_internals>/**"
            ],
            "outputCapture": "std",
            "program": "${workspaceFolder}\\dist\\index.js",
            "preLaunchTask": "tsc: build - tsconfig.json",
            "outFiles": [
                "${workspaceFolder}/dist/**/*.js"
            ]
        }
    ]
}
```
> It will be similar for RPS, just need to update the ENV var to be RPS instead of MPS
### Go
Heres's a `launch.json` that can be used for RPC-go. You'll need to launch VSCode as an administrator to be able to debug RPC as it talks to hardware: 
``` json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Run",
            "type": "go",
            "request": "launch",
            "mode": "auto",
            "program": "${workspaceFolder}/cmd",
            "args": [
                "amtinfo",
                "-bld"
            ]
        }
    ]
}
```

