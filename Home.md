# Find in Files J - CudaText Plugin

This plugin enhances the default "Find in Files" (FiF) functionality in CudaText by providing additional features inspired by Notepad++. 

## Key Features

- **Result Display in Bottom Panel:**  
  Search results are displayed in the bottom panel.

- **Additional Search Options:**
  - **Find in Current Tab** button:  
    Allows you to search for keywords exclusively within the active document.  
    *Note:* This option bypasses the `files`, `skip`, `from`, and `depth` input fields.
  
  - **Find in All Tabs** button:  
    Allows you to search for keywords across all open documents.  
    *Note:* This option also ignores the `files`, `skip`, `from`, and `depth` input fields.

- **Quick Access via Bottom Bar:**  
  A dedicated bottom bar is provided to open and manage the search results panel with ease.

## Screenshot
![Search result panel](githubimg/screenshot.jpg)

## architecture:
1. use class Bpanel in bottom_panel.py
```py
from            .bottom_panel   import *
...
bpanel = Bpanel() #ok
 class Command:
    def open_console(self):                   return bpanel.open_console()
    def close_console(self):                   return bpanel.close_console()
    def on_start2(self, ed_self):               return bpanel.close_console()
```
2. insert button
![2024-09-24 01_30_33-MINGW64__c_Users_eight_Downloads_app note_cudatext-windows-i386-1 188 0 0_py_cud](https://github.com/user-attachments/assets/08df00b3-e1b4-4627-8e41-ba039730297d)
3. implement button's function
4. store info in variable `body`  
  FiFJ needs filepath
![2024-09-24 01_19_42-MINGW64__c_Users_eight_Downloads_app note_cudatext-windows-i386-1 188 0 0_py_cud](https://github.com/user-attachments/assets/4d6d64a9-d130-47a7-9f9a-deebfbf5e9c7)
![2024-09-24 01_27_28-MINGW64__c_Users_eight_Downloads_app note_cudatext-windows-i386-1 188 0 0_py_cud](https://github.com/user-attachments/assets/b31ec6f7-83cc-456a-876b-fff6dff24c8a)
4-1. change color for keyword (optional???)
![2024-09-24 01_25_50-MINGW64__c_Users_eight_Downloads_app note_cudatext-windows-i386-1 188 0 0_py_cud](https://github.com/user-attachments/assets/ef7845ac-3110-4cd9-acd2-2c37d188d7e6)
4-2. ???ltkns = {} # otherwise too many mark?
5. bpanel.bottom_ed.insert( 0, 0, '\n'.join(body) + "\n" )
5.
  Q: How to add command in menu and Command Palette?
  A: add in install.inf
