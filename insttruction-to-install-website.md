I. Install Instruction Chemical have three  steps. 1.Attach database Chemical. 2. Create Chemical Website on IIS. 3.Configuration the connection web.config II. Detail. 1.  -     Open Sql Server  and login as below image. -Attach Database as below image. 
-2 Create Chemical Website on IIS. -     Open IIS server as below Image. 
-Create Chemical Site as below image 
-Add value as below image -Choose .Net Framework 4.0 as below image. 
3.Configuration the connection web.config -     Open Web.config file, Change information of “data source”, “User id”, “Password” in <connectionStrings> tag by information of “Server Name”, “Login”, “Password” in below imange.III. Environment installations. 1.Sql Server any version of Sql 2008 R2,2012 or later. Recommend Sqlserver 2008. 
2.Windows Server any version 2003/2008 or later. Recommend windows Server 2008. 3.Reference at: https://www.youtube.com/watch?v=eU-VVggY_VsIV. Configure Email. 1.Create folder name “Properties” in “Chemical” folder. 2.Open “Settings.settings” and edit these information: -MailServer: -MailUser: -MailPassword: -MailUrl: 3.Save and copy  “Settings.settings” into “Properties”. 
