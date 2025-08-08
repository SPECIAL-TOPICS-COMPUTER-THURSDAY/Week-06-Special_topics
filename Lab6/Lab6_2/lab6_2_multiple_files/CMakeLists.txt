idf_component_register(
    SRCS 
        "lab6_2_multiple_files.c"
        "sensor.c"
        "display.c"
        "led.c"
        "new_module.c" # <--- เพิ่มตรงนี้
    INCLUDE_DIRS 
        "."
)