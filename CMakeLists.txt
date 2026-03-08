cmake_minimum_required(VERSION 4.1)

# Set the project name
set(CMAKE_PROJECT_NAME hello_agar)

# Enable compile command to ease indexing with e.g. clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS TRUE)

project(${CMAKE_PROJECT_NAME} C)

set(CMAKE_C_STANDARD 11)

# Set the C compiler to x86_64-w64-mingw32-gcc
set(CMAKE_C_COMPILER "x86_64-w64-mingw32-gcc")

# # Define the header files
# set(HEADERS
#         # hello_agar.h
#         # external/kissfft/kiss_fft.h
# )

# Define the source files
set(SOURCES
        hello_agar.c
        # main.c
)

set(MINGWROOT "/usr/x86_64-w64-mingw32/sys-root/mingw")

# Execute agar-config to get compiler and linker flags
execute_process(COMMAND ${MINGWROOT}/bin/agar-config --cflags
                OUTPUT_VARIABLE AGAR_CFLAGS
                OUTPUT_STRIP_TRAILING_WHITESPACE
)
execute_process(COMMAND ${MINGWROOT}/bin/agar-config --libs
                OUTPUT_VARIABLE AGAR_LIBS
                OUTPUT_STRIP_TRAILING_WHITESPACE
)

# Convert the returned string into a proper CMake list
separate_arguments(AGAR_CFLAGS)
separate_arguments(AGAR_LIBS)

# Create the executable
add_executable(${CMAKE_PROJECT_NAME} ${SOURCES})

# Include the Agar flags in the compiler options
target_compile_options(${CMAKE_PROJECT_NAME} PRIVATE ${AGAR_CFLAGS}) # ChatGPT suggestion

# Link the Agar libraries
target_link_libraries(${CMAKE_PROJECT_NAME} PRIVATE ${AGAR_LIBS}) # ChatGPT suggestion

# # Set include directories for the target
# target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE external/kissfft)

# # Link the math library
# target_link_libraries(${CMAKE_PROJECT_NAME} m)
