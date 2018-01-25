The database connection is realized with the open-source software project greenDao:  
http://greenrobot.org/greendao/  

The github can be found here:  
https://github.com/greenrobot/greenDAO  

The database can easily be called:  
`DaoSession daoSession = ((DBApp) getApplication()).getDaoSession();` 
`ReportEntityDao reportEntityDao = daoSession.getReportEntityDao();`  

The database is not encrypted. For encryption the `final boolean ENCRYPTED` inside the class _DBApp_ has to be true, which can be done through recompilation for now. In later releases, this possibility could be integrated in the app settings. After upgrading the database, the version inside of _DBApp_ should be increased, so the program can recognize the changes and guarantee the database integrity.  



 
