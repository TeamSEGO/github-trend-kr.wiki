find . -name '*(#0*' -exec bash -c 'mv $0 ${0/(#0/0}' {} \;// for linux
// for windows
Dir -r| Rename-Item –NewName { $_.name –replace "\(\#0","0" }
Dir -r| Rename-Item –NewName { $_.name –replace "\)","" }