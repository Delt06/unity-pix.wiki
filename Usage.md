## Preparation

- Switch the project to the **Windows** platform.
- Set the active Graphics API to **Direct3D12** in Project Settings/Player/Other Settings:
  - ![Direct3D12](https://github.com/user-attachments/assets/40a3dccc-fc9f-4c8c-9888-0d172447fcd9)
- Close Unity and launch it again with an extra command line argument `-unity-pix-capture`:
  - In Unity Hub, find the project and press the button with 3 dots on it:
    - ![3 dots button](https://github.com/user-attachments/assets/a7f20d79-2aec-4bde-8216-8607ad636bb7)
  - Add `-unity-pix-capture` and click **Save**:
    - ![Adding the argument](https://github.com/user-attachments/assets/357498d1-f1fd-44bd-8f89-b5d0b5997395)

## Making a capture

### Scene View

In the **Scene View** window, find the PIX tools overlay and click the button in it:

![PIX button](https://github.com/user-attachments/assets/f4c77e36-fa54-4679-8c62-fb5a9da2465a)

### Game View

Open the **Game View window** and select the **Tools/Unity PIX/Capture Game View** item in the top menu.

![PIX menu item](https://github.com/user-attachments/assets/d9508b02-ca3c-436d-90f9-367d1d5f9c15)

### Working with captures

Made captures should automatically open in PIX, allowing you to inspect them immediately.

The path to the capture will appear in Unity logs:

![Path to capture](https://github.com/user-attachments/assets/0be5c69b-09a9-4182-bc5c-4a1bfa34b4fc)

The folder with captures is always created with a `.gitignore` file such that ignores the capture files.
