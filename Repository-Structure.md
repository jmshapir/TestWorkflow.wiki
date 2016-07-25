
/source		versioned
	/raw	Code to pull data not sourced from SQL
	/derived	Code to pull data from SQL or to clean data from /raw
	/analysis	Code to perform analysis
	/tables	Templates for tables
	/draft	Draft publications
	/slides	
	/lib	
	/notes	Miscellaneous notes
/output		versioned in git
		allowed to be called by code across subs
		small files
/output_local		unversioned
		allowed to be called by code across subs
		large files that are fast to reproduce
/output_large		versioned in git-annex
		allowed to be called by code across subs
		large files that are slow to reproduce (or mission critical)
/temp		unversioned
		not allowed to be called by code across subs
