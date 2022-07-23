|                                                                                                           |                                                                                                                                                                                                       |
|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 
			Get ASGS from Github
		                                                                               | 
			git
			clone https://github.com/StormSurgeLive/asgs.git
			#
			public clone remote URL
git
			clone git@github.com:StormSurgeLive/asgs.git
			    #
			recommended
			but needs ssh keys 
			
		 |
| 
			Install ASGS        
			   (interactive)
*Note:
			this takes a
			while
		                           | 
			cd
			path/to/asgs
./init-asgs.sh                               #
			starts an interactive “wizard”
		                                                                                            |
| 
			Update
			asgsh shell
*Note:
			this is usually recommended  after any “git
			pull origin master”
		 | 
			cd
			path/to/asgs
git fetch –all &amp;&amp; git checkout master 
			      #
			get the lastest “version” of ASGS
update-asgsh
			--update-shell                  #
			updates bin/asgsh
		       |
| 
			Update Python and modules*
			*Note: this consists
			of 2 commands
		                                | 
			update-asgsh
			--run-steps python --clean &amp;&amp;\
			 #
			removes python and modules
update-asgsh
			--run-steps python              #
			installs python 2.7.18 and modules
		             |
| 
			Update all Perl and modules
		                                                                        | 
			update-asgsh
			--run-steps
			perl --clean
			  &amp;&amp;\  #
			removes perl and modules
update-asgsh
			--run-steps
			perl,perl-modules   #
			installs perl
			5.32.0
			and modules
		     |
| 
			List available “steps”
		                                                                             | 
			update-asgsh
			--list-steps
		                                                                                                                                                                   |
| 
			Uninstall
			Everything*
(*except
			ADCIRC)
		                                                       | 
			update-asgsh
			–-clean
		                                                                                                                                                                        |
