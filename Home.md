`This is the script as of 2/6/15. This python code still needs to be properly formatted and tested! ####`
`#######################################################################################################`
`# begin of python script:`
`# imports`
`import glob #imports glob`
`import urllib #imports urllibrary`
`import re #imports regex re`
`import os #imports os`

`####################################################################################################`
`complete = 'Finished with UUID conversion.' #completion message; just ignore this`

`for filename in glob.glob('*.yml'): #search for yml files; in current directory`
	`print(filename) #prints file name for debug purposes`

	`f = open(filename, "r+") #opens all files corresponding loop; loops all files`

	`username = f.readline() #reads the first line; reads the first line of all files`

	`print(username) #prints the username for debug purposes`

	`newusername = username.replace('lastAccountName: ', '') #finds and replaces lastAccountName to blank`

	`f.close() #closes the file with playerdata`

	`print(newusername) #prints username from the last read file`

`#################################################################################################`

`def convertJson(): #convert username to uuid section`
    `# Define all local scope variables within the function. they wont effect variables outside the function.`

	`link = "https://api.mojang.com/users/profiles/minecraft/%s" % newusername #defines link to uuid fetch (mojang api)`
	`f2 = urllib.urlopen(link) #opens link to uuid fetch`
	`rawuuid = f2.read() #opens the page as a text file`
	`print(rawuuid) #prints the huge json string`
	`f2.close() #closes the webpage as a text file`
	`f3 = open('usage', 'r+') #opens usage file (garbage file to use for writing purposes)`
	`f3.write(rawuuid) #writes rawuuid (the huge json attributes line)`
	`print(rawuuid * 7) #debug mode stuff for rawuuid`
	
`##################################works up to this point`
	`cutrawuuid = f3.read(39) #sets cutrawuuid (reads only the first 39, which includes the entire uuid)`
	`print(cutrawuuid) #prints json for debug purposes   "}legacy":true}ue}`
	`uuid3 = cutrawuuid.replace('{{\"id":\"', '') #find and replace; cuts out the unnecessary attribute json`
	`uuid2 = uuid3.replace('\"}}legacy\":true}}ue}}', '') #find and replace; cuts out the unnecessary attribute json`
	`print(uuid2) #prints uuid2 for debug purposes`
	`uuid = uuid2.replace('\\n', '') #find and replace; cuts out the unnecessary attribute json`
	`print(uuid) #prints the actual, raw uuid, the one without dashes`
	`f3.close() # closes the garbage file`

`#################################################################################################`

`def uuidUnify():`
`#final uuid creation stage`
	`f4 = open('usage2', 'r+') #opens 2nd usage file (garbage file) `
	`f4.write(uuid) #writes uuid the raw uuid previously defined`
	`first8 = f4.read(8) #first 8 bytes define (sets first 8 bytes as a variable)`
	`f4.seek(0, 1) #go forward 8 bytes from start (command to stay at previous stopping point)`
	`second4 = f4.read(4) #second 4 bytes define (sets next 4 bytes as another variable)`
	`f4.seek(0, 1) #go forward 12 bytes from start (command to stay at previous stopping point)`
	`third4 = f4.read(4) #third 4 bytes define (sets next 4 bytes as another variable)`
	`f4.seek(0, 1) #go forward 16 bytes from start (command to stay at previous stopping point)`
	`fourth4 = f4.read(4) #fourth 4 bytes define (sets next 4 bytes as another variable)`
	`f4.seek(0, 1) #go forward 20 bytes from start (command to stay at previous stopping point)`
	`fifth12 = f4.read(12) #fifth 12 bytes define (sets next 12 bytes as another variable)`
	`f4.close() #closes second garbage file`
	`finaluuid = "%s-%s-%s-%s-%s" % (first8, second4, third4, fourth4, fifth12) #process final uuid with dashes (the one for essentials)`
	`print(finaluuid) # prints result to terminal for debug purposes`
	`segment = "segment" #sets the word segment to the variable segment for the next command.`
	`print(segment) #prints the word segment for debug purposes`
`#rename file stage	`
	`os.rename(filename, finaluuid) #renames the file (does not include .yml ending) (have to do that later)`
`print(complete) #finished; prints out finished message`