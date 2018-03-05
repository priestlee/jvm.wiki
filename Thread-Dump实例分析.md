**************************************************************************************************************************

环境描述：Ubuntu 14.04.4 LTS  

主机IP：10.1.22.4

应用服务：did-server

**************************************************************************************************************************
基本步骤参考如下：

1、使用Top命令查看CPU使用率较高的Java进程

[root@XWF-Server:/home/ubuntu]# top

Tasks: 125 total,   1 running, 124 sleeping,   0 stopped,   0 zombie
%Cpu(s):  2.9 us,  0.4 sy,  0.0 ni, 96.3 id,  0.4 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem:   8038792 total,  6798008 used,  1240784 free,   273004 buffers
KiB Swap:  8253436 total,    21896 used,  8231540 free.  3149080 cached Mem
  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND                                                                  
 2835 borgen    20   0 5965932 2.730g  22304 S   6.4 35.6  17:32.45 java                                                                     
    1 root      20   0   36420   4180   2680 S   0.0  0.1   0:03.09 init                                                                     
    2 root      20   0       0      0      0 S   0.0  0.0   0:01.06 kthreadd                                                                 
    3 root      20   0       0      0      0 S   0.0  0.0   9:36.93 ksoftirqd/0                                                              
    5 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 kworker/0:0H                                                             
    7 root      20   0       0      0      0 S   0.0  0.0 102:25.96 rcu_sched                                                                
    8 root      20   0       0      0      0 S   0.0  0.0   0:00.00 rcu_bh                                                                   
    9 root      20   0       0      0      0 S   0.0  0.0 100:43.04 rcuos/0                                                                  
   10 root      20   0       0      0      0 S   0.0  0.0   0:00.00 rcuob/0                                                                  
   11 root      rt   0       0      0      0 S   0.0  0.0   1:00.72 migration/0                                                              
   12 root      rt   0       0      0      0 S   0.0  0.0   0:39.88 watchdog/0                                                               
   13 root      rt   0       0      0      0 S   0.0  0.0   0:39.18 watchdog/1                                                               
   14 root      rt   0       0      0      0 S   0.0  0.0   0:45.95 migration/1                                                              
   15 root      20   0       0      0      0 S   0.0  0.0   0:05.71 ksoftirqd/1                                                              
   17 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 kworker/1:0H                                                             
   18 root      20   0       0      0      0 S   0.0  0.0  93:55.73 rcuos/1                                                                  
   19 root      20   0       0      0      0 S   0.0  0.0   0:00.00 rcuob/1                                                                  
   20 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 khelper                                                                  
   21 root      20   0       0      0      0 S   0.0  0.0   0:00.00 kdevtmpfs                                                                
   22 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 netns                                                                    
   23 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 perf                                                                     
   24 root      20   0       0      0      0 S   0.0  0.0   0:05.10 khungtaskd                                                               
   25 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 writeback                                                                
   26 root      25   5       0      0      0 S   0.0  0.0   0:00.00 ksmd                                                                     
   27 root      39  19       0      0      0 S   0.0  0.0   0:44.72 khugepaged                                                               
   28 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 crypto                                                                   
   29 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 kintegrityd                                                              
   30 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 bioset                                                                   
   31 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 kblockd                                                                  
   32 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 ata_sff                                                                  
   33 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 md                                                                       
   34 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 devfreq_wq  

   从命令行输出结果可看出，pid为2835的进程占用cpu最高，因此，需要挖掘pid为2835进程所对应的线程使用资源情况


2、使用Top命令加参数H、p查看CPU使用率较高的Java线程

[root@XWF-Server:/home/ubuntu]# top -H -p 2835

top - 09:47:31 up 122 days, 11:32,  4 users,  load average: 0.02, 0.06, 0.01
Threads:  56 total,   0 running,  56 sleeping,   0 stopped,   0 zombie
%Cpu(s):  1.0 us,  1.0 sy,  0.0 ni, 97.7 id,  0.2 wa,  0.0 hi,  0.2 si,  0.0 st
KiB Mem:   8038792 total,  6798396 used,  1240396 free,   273004 buffers
KiB Swap:  8253436 total,    21896 used,  8231540 free.  3149116 cached Mem
  PID USER      PR  NI    VIRT    RES    SHR S %CPU %MEM     TIME+ COMMAND                                                                   
 2952 borgen    20   0 5965932 2.730g  22304 S  0.7 35.6   4:37.31 java                                                                      
 2950 borgen    20   0 5965932 2.730g  22304 S  0.3 35.6   4:37.07 java                                                                      
 2951 borgen    20   0 5965932 2.730g  22304 S  0.3 35.6   4:36.82 java                                                                      
 2835 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.00 java                                                                      
 2838 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:06.80 java                                                                      
 2839 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.57 java                                                                      
 2840 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.59 java                                                                      
 2841 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:01.85 java                                                                      
 2842 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:05.07 java                                                                      
 2843 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.05 java                                                                      
 2844 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.06 java                                                                      
 2845 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.00 java                                                                      
 2846 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.00 java                                                                      
 2847 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.00 java                                                                      
 2848 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:28.54 java                                                                      
 2849 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:05.82 java                                                                      
 2850 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.01 java                                                                      
 2851 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.46 java                                                                      
 2852 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:01.04 java                                                                      
 2853 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.00 java                                                                      
 2854 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:59.76 java                                                                      
 2855 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.00 java                                                                      
 2857 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.24 java                                                                      
 2858 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.58 java                                                                      
 2859 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:02.38 java                                                                      
 2860 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:01.03 java                                                                      
 2861 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.90 java                                                                      
 2862 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.95 java                                                                      
 2863 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.41 java                                                                      
 2864 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:00.78 java                                                                      
 2865 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:01.29 java                                                                      
 2866 borgen    20   0 5965932 2.730g  22304 S  0.0 35.6   0:01.35 java 

 从以上输出结果可以得出，线程pid为2952占用的cpu资源较高。


3、对进程PID为2835的Java应用进行ThreadHump操作

[root@XWF-Server:/home/ubuntu]# jstack -m -l 2835 >/opt/xwf/did-server-logs/did-server.javacore.txt
或
[root@XWF-Server:/home/ubuntu]# kill -3 2835


4、通过查找PID为2952对应的16进制参数“0xB88” ，确定当前线程状态

[root@XWF-Server:/home/ubuntu]# printf "%x\n" 2952

B88


5、查看堆栈信息

[root@XWF-Server:/home/ubuntu]# jstack 2835 | grep ‘0xB88’ -C5 --color



6、依据线程状态定位、分析问题代码所在行

