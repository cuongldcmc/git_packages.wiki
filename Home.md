Welcome to the git_packages wiki!
# This shell script created by Luyentm-TSDV
# Input : List of package need to Investigation License
# Output : Tree folder of input list package, with some file have License information
# This file apply for branch Ashitaka, if you want to apply for Baron
# Please change logic to detected exist branch Baron or not.

####################################################################################
# GLOBAL VARIABLES
BRANCH_SECURITY_MASTER="ashitaka-security-master"
BRANCH_MASTER="baron-master"

####################################################################################
# Find license file
# input : package name
# output : create folder and file license
####################################################################################
find_and_copy(){
	package=$1

	find $package -type f -iname "*COPYING*" \
	-o -iname "*COPYRIGHT*" \
	-o -iname "*LICENSE*" \
	-o -name "*GPL*" \
	-o -name "*BSD*" \
	-o -iname "*APACHE*" \
	-o -name "*GFDL*" \
	-o -name "*ARPHICPL*" \
	-o -name "Artistic*" \
	| grep -v "/debian/" \
	| grep -v "/doc" \
	| grep -v "/man" \
	| grep -v "/test" \
	| grep -v "/sample"> _list_license_file_found

	list_file="`cat _list_license_file_found`"
	if [[ "$list_file" == "" ]]; then
		# if can not found any license we check in debian/copyright
		# because all of package allway contain debian/copyright
		cp --parent "$package/debian/copyright" "$FOLDER_TEMP"
		echo "===NOT FOUND NORMAL LICENSE - COPY debian/copyright=> [$package]" >> _LOG
	else
		for x in $list_file; do
			xxx=${x##*/}
			xxx1=${x%/*}
			xxx1=${xxx1##*/}
			echo "------Copy file $x" >> _LOG
			# check fiel or not
			if [[ -f $x ]]; then
				cp --parent $x "$FOLDER_TEMP"
			fi
		done
	fi
	mkdir $FOLDER_CHANGE_LOG/$1
	cp  "$1/debian/copyright" "$FOLDER_CHANGE_LOG/$1"
	cp  "$1/debian/changelog" "$FOLDER_CHANGE_LOG/$1"
}

####################################################################################
# Clone file from sever
# input : list file
# output : package file
####################################################################################
clone_package(){
	# auto detected missing package to continue cloning and copy file license
	ls $FOLDER_TEMP > _list.done
	comm -3 _list.done _list.origin | sort | uniq > _list.in
	xcounter=0
	list_package=`cat _list.in` 
	echo "=====START=====" > _LOG

	for package_name in $list_package; do
		xcounter=`expr $xcounter + 1`
		echo "$xcounter.[$package_name]" >> _LOG
		echo "---Cloning $package_name" >> _LOG
		git clone git://10.116.41.86/skelios/$package_name.git &> /dev/null
		# check clone successful or not
		if [[ "`ls | grep -w $package_name`" == "" ]]; then
			echo "===ERROR : Can not clone this : [$CURRENT_DIR] - [$package_name] - $xcounter" >> _LOG
			continue
		fi

		echo "---Clone $package_name done" >> _LOG
		cd  $package_name
		
		echo "---Trying to chechout branch : $BRANCH_MASTER" >> ../_LOG
		git checkout $BRANCH_MASTER &> /dev/null
		result=`git status | grep $BRANCH_MASTER`
		if [[ "$result" == "" ]]; then
			echo "---Cannot find branch $BRANCH_MASTER" >> ../_LOG
			cd ..
			rm -rf $package_name
		else
			echo "---We in branch $BRANCH_MASTER" >> ../_LOG
			cd ..
			# We have clone successfull, now we in parent directory
                	echo "------Find and copy license file" >> _LOG
			find_and_copy $package_name
			# remove this package
	                rm -rf $package_name
			rm  _list_license_file_found

		fi
	done
}

#################################[MAIN - PROGRAM]#####################################
FOLDER_TEMP="_temp"
FOLDER_CHANGE_LOG="_change_log"
if [[ ! -d $FOLDER_TEMP ]]; then
	mkdir $FOLDER_TEMP
fi
if [[ ! -d $FOLDER_CHANGE_LOG ]]; then
	mkdir $FOLDER_CHANGE_LOG
fi
clone_package
echo "[DONE ALL WORK]"
