####
# default/config/CMakeLists.txt:
#
# Sets a list of source files for cmake to process as part of autocoding.
####
register_fprime_config(
    CONFIGURATION_OVERRIDES
        "${CMAKE_CURRENT_LIST_DIR}/ComCfg.fpp"
        "${CMAKE_CURRENT_LIST_DIR}/CfsRouterCfg.fpp"
    INTERFACE
    # Create F Prime tasks as cFE ES child tasks so they are valid cFS tasks
    CHOOSES_IMPLEMENTATIONS
        Os_Task_Cfs
    DEPENDS
        FPrimeCfs_CfsBridge_Types
        FPrimeCfs_CfsRouter
)
