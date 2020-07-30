Welcome to the Website wiki!
#!/bin/bash
today=`date '+%Y_%m_%d__%H_%M_%S'`;
filename="/opt/scripts/abacus_btc/inc_load/inc_logs/promotion_$today.log"

#Added for Talend Alert


SCRIPT_NAME=`basename ${0} .sh`
#The Talend error file should be placed in same location as this script
TALEND_ERRLOGFILE="/opt/scripts/abacus_btc/inc_load/inc_scripts/Error_Message_snap_promo_deal.txt"
TEMPFILE="/opt/scripts/abacus_btc/inc_load/inc_logs/temp_snap_promo_deal.txt"
sqooplogfilename="/opt/scripts/abacus_btc/inc_load/inc_logs/snap_promo_deal_sqoop_job_$today.log"
hivelogfilename="/opt/scripts/abacus_btc/inc_load/inc_logs/snap_promo_deal_hive_query_$today.log"
DB2_EXIT_CODE="1"
LINUX_EXIT_CODE="2"
HDFS_EXIT_CODE="3"
HIVE_EXIT_CODE="4"
SCOOP_EXIT_CODE="5"
SUCCESS_THRESHOLD="0"
DATELOG=`date "+%d/%m/%Y %T"`
#For housekeeping
LOG_DIR=/opt/scripts/abacus_btc/inc_load/inc_logs
LOGFILE_RETENTION_DAYS="30"    
