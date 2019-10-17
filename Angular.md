# Configuration
### angular.json
This project customized the build project to allow the use of OS environmental variables. This allows pushes to a docker hub with CI.


Notice the `extra-webpack.config.js` see (the code RAW)[https://raw.githubusercontent.com/Habakuk90/tictactoe/master/TicTacToe-app/extra-webpack.config.js]

Also the project uses `"@angular-builders/custom-webpack:dev-server"` as builder to append the exta-webpack.config to the build.

To enable sass we include `"stylePreprocessorOptions"`.

base
``` json
{
  "architect": {
    "build": {
      "builder": "@angular-builders/custom-webpack:browser",
      "options": {
        "customWebpackConfig": {
          "path": "extra-webpack.config.js"
        },
        "outputPath": "dist/TicTacToe-app",
        "index": "src/index.html",
        "main": "src/main.ts",
        "polyfills": "src/polyfills.ts",
        "tsConfig": "src/tsconfig.app.json",
        "aot": false,
        "assets": [
          "src/favicon.ico",
          "src/assets"
        ],
        "styles": [
          "src/styles/main.scss"
        ],
        "stylePreprocessorOptions": {
          "includePaths": [
            "./src/styles"
          ]
        },
        "scripts": []
      },
      "serve": {
        // ...
      },
      "test": {
        // ...
      },
      "lint": {
        // ...
      }
    }
  }
}
```

npm run build | ng build --prod | build configuration 

``` json 
{
  "build": {
    "builder": "@angular-builders/custom-webpack:browser",
    "options": {
        
    },
    "configurations": {
      "production": {
        "customWebpackConfig": {
          "path": "extra-webpack.config.js"
        },
        "fileReplacements": [
          {
            "replace": "src/environments/environment.ts",
            "with": "src/environments/environment.prod.ts"
          }
        ],
        "optimization": true,
        "outputHashing": "all",
        "sourceMap": false,
        "extractCss": true,
        "namedChunks": false,
        "aot": true,
        "extractLicenses": true,
        "vendorChunk": false,
        "buildOptimizer": true,
      }
    }
  }
}
```

npm run start | ng serve
``` json
{
  "serve": {
    "builder": "@angular-builders/custom-webpack:dev-server",
    "options": {
      "customWebpackConfig": {
        "path": "extra-webpack.config.js"
      },
      "browserTarget": "TicTacToe-app:build"
    },
    "configurations": {
      "production": {
        "browserTarget": "TicTacToe-app:build:production"
      }
    }
  }
}
```

npm run test | ng test --watch=false | ng test

``` json
{
  "test": {
    "builder": "@angular-devkit/build-angular:karma",
    "options": {
      "main": "src/test.ts",
      "polyfills": "src/polyfills.ts",
      "tsConfig": "src/tsconfig.spec.json",
      "karmaConfig": "src/karma.conf.js",
      "styles": [
        "src/styles/main.scss"
      ],
      "stylePreprocessorOptions": {
        "includePaths": [
          "./src/styles"
        ]
      },
      "scripts": [],
      "assets": [
        "src/favicon.ico",
        "src/assets"
      ],
      "fileReplacements": [
        {
          "replace": "src/environments/environment.ts",
          "with": "src/environments/environment.test.ts"
        }
      ]
    },
    "configurations": {
      "test": {
        "fileReplacements": [
          {
            "replace": "src/environments/environment.ts",
            "with": "src/environments/environment.test.ts"
          }
        ]
      }
    }
  }
}
```