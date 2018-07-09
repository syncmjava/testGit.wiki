Welcome to the testGit wiki!
	git config --global core.autocrlf false
	
	git config --global core.filemode false
	
	git config --global core.safecrlf true
	
	
	Merge remote-tracking branch 'origin/feat-testProjstatus' into feat-testProjstatus
	
	
	git remote -v
	
	git remote add upstrmtestProj git@github.jp.testtest.com:testProj-Q/testProj.git
	
	git fetch upstrmtestProj
	
	git merge upstrmtestProj/testProj-dev
	
	git push origin testProj-dev