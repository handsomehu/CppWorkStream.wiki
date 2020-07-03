# Append library path to bash config
### export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/lib:/usr/lib:/usr/local/lib:/home/leon/CppJourney/CppWorkStream/ManualLog/ManualOrder/libfiles

# Core Dump Related Set up
### ulimit -c unlimited
### vim /etc/sysctl.conf 
### Add two lines into "sysctl.conf"
### kernel.core_pattern = /var/core/core_%e_%p
### kernel.core_uses_pid = 0
