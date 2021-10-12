#!/bin/bash
linetotal=$(wc -l uid.log)
linecount=0
linehead=0
linearray=()
while IFS= read line
do
	linecount=$(( $linecount + 1 ))
	if echo $line | grep -q "128912891289"; then
		#echo $linecount
		for (( i=$linecount; i>0; i-- ))
		do
                        headline=$(sed -n "${i}p" uid.log)
                        if echo $headline | grep -q -v '^===='; then
				continue
	 		else
				linearray+=("$i")
				break
			fi
		done
	fi
done < 'uid.log'
echo ${linearray[1]}``