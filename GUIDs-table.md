Here is a table of supported GUIDs for special folders.

These GUIDs can be passed to `ShellLinkHelper.setSpecialFolderTarget` function. Use the `Registry` class to access some predefined constants or get the GUIDs by name. Note that, you can add your own GUIDs available on your system using `Registry.registerClsid` function. If you discover some common ones I missed, please consider making a PR.

|                                                            | Windows XP | Windows 7 | Windows 10 | Name                      
|------------------------------------------------------------|:----------:|:---------:|:----------:|---------------------------
|D20EA4E1&#8209;3957&#8209;11D2&#8209;A40B&#8209;0C5020524153|      +     |     +     |      +     | CommonAdministrativeTools 
|450D8FBA&#8209;AD25&#8209;11D0&#8209;98A8&#8209;0800361B1103|      +     |     +     |      +     | Documents                 
|645FF040&#8209;5081&#8209;101B&#8209;9F08&#8209;00AA002F954E|      +     |     +     |      +     | RecycleBin                
|D20EA4E1&#8209;3957&#8209;11D2&#8209;A40B&#8209;0C5020524152|      +     |           |            | Fonts                     
|D34A6CA6&#8209;62C2&#8209;4C34&#8209;8A7C&#8209;14709C1AD938|            |     +     |      +     | Links                     
|B155BDF8&#8209;02F0&#8209;451E&#8209;9A26&#8209;AE317CFD7779|            |     +     |      +     | NetHood                   
|ED50FC29&#8209;B964&#8209;48A9&#8209;AFB3&#8209;15EBB9B97F36|            |     +     |      +     | PrintHood                 
|4336A54D&#8209;038B&#8209;4685&#8209;AB02&#8209;99BB52D3FB8B|            |     +     |      +     | Public                    
|1F3427C8&#8209;5C10&#8209;4210&#8209;AA03&#8209;2EE45287D668|            |     +     |      +     | UserPinned                
|0DB7E03F&#8209;FC29&#8209;4DC6&#8209;9020&#8209;FF41B59E513A|            |           |      +     | 3DObjects                 
|B4BFCC3A&#8209;DB2C&#8209;424C&#8209;B029&#8209;7FE99A87C641|            |           |      +     | Desktop                   
|374DE290&#8209;123F&#8209;4565&#8209;9164&#8209;39C4925E467B|            |           |      +     | Downloads                 
|D3162B92&#8209;9365&#8209;467A&#8209;956B&#8209;92703ACA08AF|            |           |      +     | LocalDocuments            
|088E3905&#8209;0323&#8209;4B02&#8209;9826&#8209;5D99428E115F|            |           |      +     | LocalDownloads            
|3DFDF296&#8209;DBEC&#8209;4FB4&#8209;81D1&#8209;6A3438BCF4DE|            |           |      +     | LocalMusic                
|24AD3AD4&#8209;A569&#8209;4530&#8209;98E1&#8209;AB02F9417AA8|            |           |      +     | LocalPictures             
|F86FA3AB&#8209;70D2&#8209;4FC7&#8209;9C99&#8209;FCBF05467F3A|            |           |      +     | LocalVideos               
|1CF1260C&#8209;4DD0&#8209;4EBB&#8209;811F&#8209;33C572699FDE|            |           |      +     | MyMusic                   
|3ADD1653&#8209;EB32&#8209;4CB0&#8209;BBD7&#8209;DFA0ABB5ACCA|            |           |      +     | MyPictures                
|A0953C92&#8209;50DC&#8209;43BF&#8209;BE83&#8209;3742FED03C9C|            |           |      +     | MyVideo                   
|018D5C66&#8209;4533&#8209;4307&#8209;9B53&#8209;224DE2ED1FE6|            |           |      +     | OneDrive                  
|A8CDFF1C&#8209;4878&#8209;43BE&#8209;B5FD&#8209;F8091C1C60D0|            |           |      +     | Personal                  
|F8278C54&#8209;A712&#8209;415B&#8209;B593&#8209;B77A2BE0DDA9|            |           |      +     | Profile                   
|5B934B42&#8209;522B&#8209;4C34&#8209;BBFE&#8209;37A3EF7B9C90|            |           |      +     | Public_1                  

Typical paths for Windows Vista+ are below (for Windows XP replace `C:\Users` with `C:\Documents and Settings`)

| Name                      | Typical path 
|---------------------------|--------------
| CommonAdministrativeTools |C:\\&#x200B;ProgramData\\&#x200B;Microsoft\\&#x200B;Windows\\&#x200B;Start Menu\\&#x200B;Programs\\&#x200B;Administrative Tools
| Documents                 |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;Documents
| RecycleBin                |C:\\&#x200B;$Recycle.Bin\\&#x200B;\<id\>
| Fonts                     |C:\\&#x200B;Windows\\&#x200B;Fonts
| Links                     |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;Links
| NetHood                   |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;AppData\\&#x200B;Roaming\\&#x200B;Microsoft\\&#x200B;Windows\\&#x200B;Network Shortcuts
| PrintHood                 |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;AppData\\&#x200B;Roaming\\&#x200B;Microsoft\\&#x200B;Windows\\&#x200B;Printer Shortcuts
| Public                    |C:\\&#x200B;Users\\&#x200B;Public
| UserPinned                |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;AppData\\&#x200B;Roaming\\&#x200B;Microsoft\\&#x200B;Internet Explorer\\&#x200B;Quick Launch\\&#x200B;User Pinned
| 3DObjects                 |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;3D Objects
| Desktop                   |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;Desktop
| Downloads                 |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;Downloads
| LocalDocuments            |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;Documents
| LocalDownloads            |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;Downloads
| LocalMusic                |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;Music
| LocalPictures             |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;Pictures
| LocalVideos               |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;Videos
| MyMusic                   |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;Music
| MyPictures                |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;Pictures
| MyVideo                   |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;Videos
| OneDrive                  |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;OneDrive
| Personal                  |C:\\&#x200B;Users\\&#x200B;\<user\>\\&#x200B;Documents
| Profile                   |C:\\&#x200B;Users\\&#x200B;\<user\>
| Public_1                  |C:\\&#x200B;Users\\&#x200B;Public
