name: My First CI Pipeline

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Welcome
        run: echo "My first CI/CD pipeline!"

      - name: Test
        run: echo "Testing successful!"
