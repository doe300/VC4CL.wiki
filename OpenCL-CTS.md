Lists all [OpenCL CTS 1.2](https://github.com/KhronosGroup/OpenCL-CTS/tree/cl12_trunk) test-cases and their status of support. Entries without any status are still untested.

### Computeinfo (computeinfo/computeinfo)
PASSED

### Basic (basic/test_basic)
Run with work-size of 8

| Test name                           | Status | Reason |
|-------------------------------------|--------|--------|
| hostptr                             | PASSED ||
| fpmath_float                        | PASSED ||
| fpmath_float2                       | PASSED ||
| fpmath_float4                       | PASSED ||
| intmath_int                         | PASSED ||
| intmath_int2                        | PASSED ||
| intmath_int4                        | PASSED ||
| intmath_long                        | skipped ||
| intmath_long2                       | skipped ||
| intmath_long4                       | skipped ||
| hiloeo                              | FAILED | long tests (takes some time) |
| if                                  | PASSED ||
| sizeof                              | PASSED | *skipped long, image, sampler* |
| loop                                | PASSED ||
| pointer_cast                        | PASSED ||
| local_arg_def                       | FAILED | result value mismatch (PASSES on emulator) |
| local_kernel_def                    | FAILED | result value mismatch (PASSES on emulator) |
| local_kernel_scope                  | FAILED | "Local max validation failed!" |
| constant                            | FAILED ||
| constant_source                     | PASSED ||
| readimage                           | skipped ||
| readimage_int16                     | skipped ||
| readimage_fp32                      | skipped ||
| writeimage                          | skipped ||
| writeimage_int16                    | skipped ||
| writeimage_fp32                     | skipped ||
| mri_one                             | skipped ||
| mri_multiple                        | skipped ||
| image_r8                            | skipped ||
| barrier                             | FAILED ||
| int2float                           | PASSED ||
| float2int                           | PASSED ||
| imagereadwrite                      | skipped ||
| imagereadwrite3d                    | skipped ||
| readimage3d                         | skipped ||
| readimage3d_int16                   | skipped ||
| readimage3d_fp32                    | skipped ||
| bufferreadwriterect                 | FAILED | "clEnqueueCopyBufferRect failed" for input/output the same buffer |
| arrayreadwrite                      | PASSED ||
| arraycopy                           | PASSED ||
| imagearraycopy                      | skipped ||
| imagearraycopy3d                    | skipped ||
| imagecopy                           | skipped ||
| imagecopy3d                         | skipped ||
| imagerandomcopy                     | skipped ||
| arrayimagecopy                      | skipped ||
| arrayimagecopy3d                    | skipped ||
| imagenpot                           | skipped ||
| vload_global                        | PASSED ||
| vload_local                         | PASSED ||
| vload_constant                      | PASSED ||
| vload_private                       | PASSED ||
| vstore_global                       | PASSED ||
| vstore_local                        | PASSED ||
| vstore_private                      | PASSED ||
| createkernelsinprogram              | PASSED ||
| imagedim_pow2                       | skipped ||
| imagedim_non_pow2                   | skipped ||
| image_param                         | skipped ||
| image_multipass_integer_coord       | skipped ||
| image_multipass_float_coord         | skipped ||
| explicit_s2v_bool                   | skipped ||
| explicit_s2v_char                   | PASSED ||
| explicit_s2v_uchar                  | PASSED ||
| explicit_s2v_short                  | PASSED ||
| explicit_s2v_ushort                 | PASSED ||
| explicit_s2v_int                    | PASSED ||
| explicit_s2v_uint                   | PASSED ||
| explicit_s2v_long                   | skipped ||
| explicit_s2v_ulong                  | skipped ||
| explicit_s2v_float                  | PASSED ||
| explicit_s2v_double                 | skipped ||
| enqueue_map_buffer                  | PASSED ||
| enqueue_map_image                   | skipped ||
| work_item_functions                 | PASSED ||
| astype                              | FAILED | result value mismatch, same type-width only. compilation error (as_xxx "not normalized instruction found") |
| async_copy_global_to_local          | FAILED | compilation error ("filling dynamically sized memory is not yet implemented") |
| async_copy_local_to_global          | FAILED | compilation error ("filling dynamically sized memory is not yet implemented") |
| async_strided_copy_global_to_local  | FAILED | compilation error ("filling dynamically sized memory is not yet implemented") |
| async_strided_copy_local_to_global  | FAILED | compilation error ("filling dynamically sized memory is not yet implemented") |
| prefetch                            | PASSED | *prefetch is no-op* |
| kernel_call_kernel_function         | PASSED ||
| host_numeric_constants              | PASSED ||
| kernel_numeric_constants            | PASSED ||
| kernel_limit_constants              | PASSED | *Skipping INFINITY and NAN tests on embedded device (INF/NAN not supported on this device)* |
| kernel_preprocessor_macros          | PASSED ||
| parameter_types                     | PASSED ||
| vector_creation                     | PASSED | *8-element vectors take a lot longer than 1,2 ,3 or 4 to compile (both optimizer and code-generation)* |
| vec_type_hint                       | PASSED ||
| kernel_memory_alignment_local       | FAILED | Vector size 32 not aligned properly for parameter (actually is vector size 16, which is not checked for local/constant memory. Also, buffer itself is 4kB aligned...) |
| kernel_memory_alignment_global      | FAILED | Vector size 32 not aligned properly for parameter (... in test result check, the result data is ulong on host, but uint on device. Bug in test?) |
| kernel_memory_alignment_constant    | FAILED | Vector size 32 not aligned properly for parameter |
| kernel_memory_alignment_private     | PASSED ||
| global_work_offsets                 | PASSED ||
| get_global_offset                   | PASSED ||


### API (api/test_api)
Run with work-size of 8

| Test name                           | Status | Reason |
|-------------------------------------|--------|--------|
| get_platform_info                   | PASSED ||
| get_sampler_info                    | skipped ||
| get_command_queue_info              | PASSED ||
| get_context_info                    | PASSED ||
| get_device_info                     | PASSED ||
| enqueue_task                        | PASSED ||
| binary_get                          | PASSED ||
| binary_create                       | PASSED ||
| kernel_required_group_size          | PASSED ||
| release_kernel_order                | PASSED ||
| release_during_execute              | PASSED ||
| load_single_kernel                  | PASSED ||
| load_two_kernels                    | PASSED ||
| load_two_kernels_in_one             | PASSED ||
| load_two_kernels_manually           | PASSED ||
| get_program_info_kernel_names       | PASSED ||
| get_kernel_arg_info                 | PASSED ||
| create_kernels_in_program           | PASSED ||
| get_kernel_info                     | PASSED ||
| execute_kernel_local_sizes          | PASSED ||
| set_kernel_arg_by_index             | PASSED ||
| set_kernel_arg_constant             | PASSED ||
| set_kernel_arg_struct_array         | PASSED ||
| kernel_global_constant              | PASSED ||
| min_max_thread_dimensions           | PASSED ||
| min_max_work_items_sizes            | PASSED ||
| min_max_work_group_size             | PASSED ||
| min_max_read_image_args             | skipped ||
| min_max_write_image_args            | skipped ||
| min_max_mem_alloc_size              | PASSED ||
| min_max_image_2d_width              | skipped ||
| min_max_image_2d_height             | skipped ||
| min_max_image_3d_width              | skipped ||
| min_max_image_3d_height             | skipped ||
| min_max_image_3d_depth              | skipped ||
| min_max_image_array_size            | skipped ||
| min_max_image_buffer_size           | skipped ||
| min_max_parameter_size              | PASSED ||
| min_max_samplers                    | skipped ||
| min_max_constant_buffer_size        | FAILED | CL_OUT_OF_RESOURCES (is there a maximum size the mailbox can allocate?) |
| min_max_constant_args               | FAILED | compilation error (register-allocation, since kernel has 64 args) |
| min_max_compute_units               | PASSED ||
| min_max_address_bits                | PASSED ||
| min_max_single_fp_config            | PASSED ||
| min_max_double_fp_config            | PASSED ||
| min_max_local_mem_size              | FAILED | CL_OUT_OF_RESOURCES | 
| min_max_kernel_preferred_work_group_size_multiple | PASSED ||
| min_max_execution_capabilities      | PASSED ||
| min_max_queue_properties            | PASSED ||
| min_max_device_version              | PASSED ||
| min_max_language_version            | PASSED ||
| kernel_arg_changes                  | PASSED ||
| kernel_arg_multi_setup_random       | PASSED ||
| native_kernel                       | PASSED ||
| create_context_from_type            | PASSED |
| platform_extensions                 | PASSED ||
| get_platform_ids                    | PASSED ||
| bool_type                           | PASSED ||
| repeated_setup_cleanup              | PASSED ||
| retain_queue_single                 | PASSED ||
| retain_queue_multiple               | PASSED ||
| retain_mem_object_single            | PASSED ||
| retain_mem_object_multiple          | PASSED ||
| min_data_type_align_size_alignment  | PASSED ||
| mem_object_destructor_callback      | FAILED | wrong order, somehow there is an offset of 1 to the correct order (1 and 3 instead of 0 and 2) |
| null_buffer_arg                     | FAILED | compilation error (long in kernel code) |
| get_buffer_info                     | PASSED ||
| get_image2d_info                    | skipped ||
| get_image3d_info                    | skipped ||
| get_image1d_info                    | skipped ||
| get_image1d_array_info              | skipped ||
| get_image2d_array_info              | skipped ||


### Compiler (compiler/test_compiler)

| Test name                                              | Status | Reason |
|--------------------------------------------------------|--------|--------|
| load_program_source                                    | PASSED ||
| load_multistring_source                                | PASSED ||
| load_two_kernel_source                                 | PASSED ||
| load_null_terminated_source                            | PASSED ||
| load_null_terminated_multi_line_source                 | PASSED ||
| load_null_terminated_partial_multi_line_source         | PASSED ||
| load_discreet_length_source                            | PASSED ||
| get_program_source                                     | PASSED ||
| get_program_build_info                                 | PASSED ||
| get_program_info                                       | PASSED ||
| large_compile                                          | PASSED ||
| async_build                                            | PASSED | *not really run asynchronously* |
| options_build_optimizations                            | FAILED | -werror fails (some warnings in compilation |
| options_build_macro                                    | PASSED ||
| options_build_macro_existence                          | PASSED ||
| options_include_directory                              | FAILED | include path not found |
| options_denorm_cache                                   | PASSED ||
| preprocessor_define_udef                               | PASSED ||
| preprocessor_include                                   | FAILED | include path not found, wrong relative directory |
| preprocessor_line_error                                | FAILED | wrong status returned? |
| preprocessor_pragma                                    | PASSED ||
| compiler_defines_for_extensions                        | PASSED ||
| image_macro                                            | PASSED ||
| simple_compile_only                                    | PASSED ||
| simple_static_compile_only                             | PASSED ||
| simple_extern_compile_only                             | PASSED ||
| simple_compile_with_callback                           | PASSED ||
| simple_embedded_header_compile                         | PASSED ||
| simple_link_only                                       | PASSED ||
| two_file_regular_variable_access                       | FAILED | "Unable to compile a program that tries to access a regular variable!" |
| two_file_regular_struct_access                         | FAILED | "Unable to compile a program that tries to access a regular struct!" |
| two_file_regular_function_access                       | FAILED | "Unable to compile a program that tries to access a regular function!" |
| simple_link_with_callback                              | PASSED ||
| simple_embedded_header_link                            | FAILED | compilation error |
| execute_after_simple_compile_and_link                  | PASSED ||
| execute_after_simple_compile_and_link_no_device_info   | PASSED ||
| execute_after_simple_compile_and_link_with_defines     | PASSED ||
| execute_after_simple_compile_and_link_with_callbacks   | PASSED ||
| execute_after_simple_library_with_link                 | FAILED | "unable to create an executable from a binary and a library" |
| execute_after_two_file_link                            | FAILED ||
| execute_after_embedded_header_link                     | FAILED | Unable to compile a simple program with embedded header! (CL_COMPILER_NOT_AVAILABLE) |
| execute_after_included_header_link                     | FAILED | "Unable to create directory foo!" |
| execute_after_serialize_reload_object                  | PASSED ||
| execute_after_serialize_reload_library                 | FAILED | "unable to create an executable from a binary and a library" |
| simple_library_only                                    | PASSED ||
| simple_library_with_callback                           | PASSED ||
| simple_library_with_link                               | FAILED ||
| two_file_link                                          | FAILED ||
| multi_file_libraries                                   | FAILED ||
| multiple_files                                         | FAILED ||
| multiple_libraries                                     | FAILED ||
| multiple_files_multiple_libraries                      | FAILED ||
| multiple_embedded_headers                              | FAILED | Unable to compile a simple program! (CL_COMPILER_NOT_AVAILABLE) |
| program_binary_type                                    | FAILED | "unable to create an executable from a binary and a library" |
| compile_and_link_status_options_log                    | FAILED | Unable to compile a simple program! (CL_COMPILER_NOT_AVAILABLE) |


### Common Functions (commonfns/test_commonfns)
Run with work-size of 8

| Test name       | Status | Reason |
|-----------------|--------|--------|
| clamp           | PASSED ||
| degrees         | FAILED | result value mismatch (ULP) |
| fmax            | PASSED ||
| fmaxf           | PASSED ||
| fmin            | PASSED ||
| fminf           | PASSED ||
| max             | PASSED ||
| maxf            | PASSED ||
| min             | PASSED ||
| minf            | PASSED ||
| mix             | PASSED ||
| radians         | FAILED | result value mismatch (ULP) |
| step            | FAILED | float2 test failed |
| stepf           | FAILED | float2 test failed |
| smoothstep      | PASSED ||
| smoothstepf     | PASSED ||
| sign            | PASSED ||


### Geometric Functions (geometrics/test_geometrics)
Run with work-size of 8

| Test name             | Status | Reason |
|-----------------------|--------|--------|
| geom_cross            | PASSED ||
| geom_dot              | PASSED ||
| geom_distance         | FAILED | value mismatch (-Inf instead of 2^63 for very large values) |
| geom_fast_distance    | PASSED ||
| geom_length           | FAILED | value mismatch |
| geom_fast_length      | PASSED ||
| geom_normalize        | PASSED ||
| geom_fast_normalize   | PASSED ||

 
### Relationals (relationals/test_relationals)
Run with work-size of 8

| Test name                       | Status | Reason |
|---------------------------------|--------|--------|
| relational_any                  | FAILED | compilation error for long tests |
| relational_all                  | FAILED | compilation error for long tests |
| relational_bitselect            | FAILED | compilation error for long tests |
| relational_select_signed        | FAILED | value mismatch (for all types), compilation error for long tests |
| relational_select_unsigned      | FAILED | value mismatch (for all types), compilation error for long tests |
| relational_isequal              | FAILED | fails for NaN (does not recognize as equal) |
| relational_isnotequal           | FAILED | fails for NaN (does not recognize as equal) |
| relational_isgreater            | FAILED | fails for comparisons with NaN |
| relational_isgreaterequal       | FAILED | fails for comparisons with NaN |
| relational_isless               | FAILED | fails for comparisons with NaN |
| relational_islessequal          | FAILED | fails for comparisons with NaN |
| relational_islessgreater        | FAILED | fails for comparisons with NaN |
| shuffle_copy                    | FAILED | value mismatch (uchar3 -> uchar3), runs long |
| shuffle_function_call           | FAILED | value mismatch (to higher vectors, e.g. char2 -> char3, char3-> char4) |
| shuffle_array_cast              | FAILED | value mismatch (to higher vectors, e.g. char2 -> char3, char3-> char4), register association error |
| shuffle_built_in                | PASSED ||
| shuffle_built_in_dual_input     | FAILED | value mismatch (char16 -> char2), compilation error (verification, writing to source of vector rotation in previous instruction)  |

### Thread Dimensions (thread_dimensions/test_thread_dimensions)
Run with work-size of 8

| Test name                       | Status | Reason |
|---------------------------------|--------|--------|
| quick_1d_explicit_local         | FAILED | error in CTS source, identifier final_x_size is split up (final_x_    size) |
| quick_2d_explicit_local
| quick_3d_explicit_local
| quick_1d_implicit_local
| quick_2d_implicit_local
| quick_3d_implicit_local
| full_1d_explicit_local
| full_2d_explicit_local
| full_3d_explicit_local
| full_1d_implicit_local
| full_2d_implicit_local
| full_3d_implicit_local
		
		
### Atomics (atomics/test_atomics)

| Test name                       | Status | Reason |
|---------------------------------|--------|--------|
| atomic_add                      | PASSED ||
| atomic_sub                      | PASSED ||
| atomic_xchg                     | PASSED ||
| atomic_min                      | PASSED ||
| atomic_max                      | PASSED ||
| atomic_inc                      | PASSED ||
| atomic_dec                      | PASSED ||
| atomic_cmpxchg                  | PASSED ||
| atomic_and                      | PASSED ||
| atomic_or                       | PASSED ||
| atomic_xor                      | PASSED ||
| atomic_add_index                | PASSED ||
| atomic_add_index_bin            | PASSED ||

### Profiling (profiling/test_profiling)

| Test name                       | Status | Reason |
|---------------------------------|--------|--------|
| read_array_int                  | PASSED ||
| read_array_uint                 | PASSED ||
| read_array_long                 | skipped ||
| read_array_ulong                | skipped ||
| read_array_short                | PASSED ||
| read_array_ushort               | PASSED ||
| read_array_float                | PASSED ||
| read_array_char                 | PASSED ||
| read_array_uchar                | PASSED ||
| read_array_struct               | PASSED ||
| write_array_int                 | PASSED ||
| write_array_uint                | PASSED ||
| write_array_long                | skipped ||
| write_array_ulong               | skipped ||
| write_array_short               | PASSED ||
| write_array_ushort              | PASSED ||
| write_array_float               | PASSED ||
| write_array_char                | PASSED ||
| write_array_uchar               | PASSED ||
| write_array_struct              | PASSED ||
| read_image_float                | skipped ||
| read_image_int                  | skipped ||
| read_image_uint                 | skipped ||
| write_image_float               | skipped ||
| write_image_char                | skipped ||
| write_image_uchar               | skipped ||
| copy_array                      | PASSED ||
| copy_partial_array              | PASSED ||
| copy_image                      | skipped ||
| copy_array_to_image             | skipped ||
| execute                         | skipped ||

### Events (events/test_events)

| Test name                                                          | Status | Reason |
|--------------------------------------------------------------------|--------|--------|
| event_get_execute_status                                           | PASSED ||
| event_get_write_array_status                                       | PASSED ||
| event_get_read_array_status                                        | PASSED ||
| event_get_info                                                     | PASSED ||
| event_wait_for_execute                                             | PASSED ||
| event_wait_for_array                                               | PASSED ||
| event_flush                                                        | PASSED ||
| event_finish_execute                                               | PASSED ||
| event_finish_array                                                 | PASSED ||
| event_release_before_done                                          | PASSED ||
| event_enqueue_marker                                               | PASSED ||
| event_enqueue_marker_with_event_list                               | PASSED ||
| event_enqueue_barrier_with_event_list                              | PASSED ||
| out_of_order_event_waitlist_single_queue                           | skipped ||
| out_of_order_event_waitlist_multi_queue                            | skipped ||
| out_of_order_event_waitlist_multi_queue_multi_device               | skipped ||
| out_of_order_event_enqueue_wait_for_events_single_queue            | skipped ||
| out_of_order_event_enqueue_wait_for_events_multi_queue             | skipped ||
| out_of_order_event_enqueue_wait_for_events_multi_queue_multi_device| skipped ||
| out_of_order_event_enqueue_marker_single_queue                     | skipped ||
| out_of_order_event_enqueue_marker_multi_queue                      | skipped ||
| out_of_order_event_enqueue_marker_multi_queue_multi_device         | skipped ||
| out_of_order_event_enqueue_barrier_single_queue                    | skipped ||
| waitlists                                                          | skipped ||
| test_userevents                                                    | PASSED ||
| callbacks                                                          | PASSED ||
| callbacks_simultaneous                                             | PASSED ||
| userevents_multithreaded                                           | PASSED ||

### Allocations (allocations/test_allocations)

| Test name                       | Status | Reason |
|---------------------------------|--------|--------|
| single 5 all                    | PASSED ||
| multiple 5 all                  | PASSED ||


### Printf (printf/test_printf)
Not supported 

### Buffers (buffers/test_buffers)
Run with work-size of 8

| Test name                               | Status | Reason |
|-----------------------------------------|--------|--------|
| buffer_read_async_int                   | PASSED ||
| buffer_read_async_uint                  | PASSED ||
| buffer_read_async_long                  | skipped ||
| buffer_read_async_ulong                 | skipped ||
| buffer_read_async_short                 | PASSED || 
| buffer_read_async_ushort                | PASSED ||
| buffer_read_async_char                  | PASSED ||
| buffer_read_async_uchar                 | PASSED ||
| buffer_read_async_float                 | PASSED ||
| buffer_read_array_barrier_int           | PASSED ||
| buffer_read_array_barrier_uint          | PASSED ||
| buffer_read_array_barrier_long          | skipped ||
| buffer_read_array_barrier_ulong         | skipped ||
| buffer_read_array_barrier_short         | PASSED ||
| buffer_read_array_barrier_ushort        | PASSED ||
| buffer_read_array_barrier_char          | PASSED ||
| buffer_read_array_barrier_uchar         | PASSED ||
| buffer_read_array_barrier_float         | PASSED ||
| buffer_read_int                         | PASSED ||
| buffer_read_uint                        | PASSED ||
| buffer_read_long                        | skipped ||
| buffer_read_ulong                       | skipped ||
| buffer_read_short                       | PASSED ||
| buffer_read_ushort                      | PASSED ||
| buffer_read_float                       | PASSED ||
| buffer_read_half                        | not implemented ||
| buffer_read_char                        | PASSED ||
| buffer_read_uchar                       | PASSED ||
| buffer_read_struct                      | PASSED ||
| buffer_read_random_size                 | PASSED ||
| buffer_map_read_int                     | PASSED ||
| buffer_map_read_uint                    | PASSED ||
| buffer_map_read_long                    | skipped ||
| buffer_map_read_ulong                   | skipped ||
| buffer_map_read_short                   | PASSED ||
| buffer_map_read_ushort                  | PASSED ||
| buffer_map_read_char                    | PASSED ||
| buffer_map_read_uchar                   | PASSED ||
| buffer_map_read_float                   | PASSED ||
| buffer_map_read_struct                  | PASSED ||
| buffer_map_write_int                    | PASSED ||
| buffer_map_write_uint                   | PASSED ||
| buffer_map_write_long                   | skipped ||
| buffer_map_write_ulong                  | skipped ||
| buffer_map_write_short                  | PASSED ||
| buffer_map_write_ushort                 | PASSED ||
| buffer_map_write_char                   | PASSED ||
| buffer_map_write_uchar                  | PASSED ||
| buffer_map_write_float                  | PASSED ||
| buffer_map_write_struct                 | PASSED ||
| buffer_write_int                        | PASSED ||
| buffer_write_uint                       | PASSED ||
| buffer_write_short                      | PASSED ||
| buffer_write_ushort                     | PASSED ||
| buffer_write_char                       | PASSED ||
| buffer_write_uchar                      | PASSED ||
| buffer_write_float                      | PASSED ||
| buffer_write_half                       | not implemented ||
| buffer_write_long                       | skipped ||
| buffer_write_ulong                      | skipped || 
| buffer_write_struct                     | PASSED || 
| buffer_write_async_int                  | PASSED ||
| buffer_write_async_uint                 | PASSED ||
| buffer_write_async_short                | PASSED ||
| buffer_write_async_ushort               | PASSED ||
| buffer_write_async_char                 | PASSED ||
| buffer_write_async_uchar                | PASSED ||
| buffer_write_async_float                | PASSED ||
| buffer_write_async_long                 | skipped ||
| buffer_write_async_ulong                | skipped ||
| buffer_copy                             | PASSED || 
| buffer_partial_copy                     | PASSED ||
| mem_read_write_flags                    | PASSED ||
| mem_write_only_flags                    | PASSED ||
| mem_read_only_flags                     | PASSED ||
| mem_copy_host_flags                     | PASSED ||
| mem_alloc_ref_flags                     | not implemented |
| array_info_size                         | PASSED || 
| sub_buffers_read_write                  | FAILED | compilation error, "Validation failure outside of a sub-buffer! (Shouldn't be possible, but it happened" *runs VERY long* |
| sub_buffers_read_write_dual_devices     | skipped ||
| sub_buffers_overlapping                 | FAILED | validation failed |
| buffer_fill_int                         | PASSED || 
| buffer_fill_uint                        | PASSED ||
| buffer_fill_short                       | PASSED ||
| buffer_fill_ushort                      | PASSED ||
| buffer_fill_char                        | PASSED ||
| buffer_fill_uchar                       | PASSED ||
| buffer_fill_long                        | skipped ||
| buffer_fill_ulong                       | skipped ||
| buffer_fill_float                       | PASSED || 
| buffer_fill_struct                      | PASSED ||
| buffer_migrate                          | PASSED ||
| image_migrate                           | skipped ||

### Images (API Info) (images/clGetInfo/test_cl_get_info)
SKIPPED

### Images (Kernel Methods) (images/kernel_image_methods/test_kernel_image_methods )
SKIPPED

### Images (Kernel) (images/kernel_read_write/test_image_streams CL_FILTER_NEAREST)
SKIPPED

### Images (Kernel pitch) (images/kernel_read_write/test_image_streams use_pitches CL_FILTER_NEAREST)
SKIPPED

### Images (Kernel max size) (images/kernel_read_write/test_image_streams max_images CL_FILTER_NEAREST)
SKIPPED

### Images (clCopyImage) (images/clCopyImage/test_cl_copy_images)
SKIPPED

### Images (clCopyImage max size) (images/clCopyImage/test_cl_copy_images max_images )
SKIPPED

### Images (clReadWriteImage) (images/clReadWriteImage/test_cl_read_write_images )
SKIPPED

### Images (clReadWriteImage pitch) (images/clReadWriteImage/test_cl_read_write_images use_pitches )
SKIPPED

### Images (clReadWriteImage max size) (images/clReadWriteImage/test_cl_read_write_images max_images )
SKIPPED

### Images (clFillImage) (images/clFillImage/test_cl_fill_images )
SKIPPED

### Images (clFillImage pitch) (images/clFillImage/test_cl_fill_images use_pitches )
SKIPPED

### Images (clFillImage max size) (images/clFillImage/test_cl_fill_images max_images )
SKIPPED

### Images (Samplerless) (images/samplerlessReads/test_samplerless_reads )
SKIPPED

### Images (Samplerless pitch) (images/samplerlessReads/test_samplerless_reads use_pitches )
SKIPPED

### Images (Samplerless max size) (images/samplerlessReads/test_samplerless_reads max_images )
SKIPPED

### Mem (Host Flags) (mem_host_flags/test_mem_host_flags)

| Test name                          | Status | Reason |
|------------------------------------|--------|--------|
| test_mem_host_read_only_buffer     | PASSED ||
| test_mem_host_read_only_subbuffer  | FAILED ||
| test_mem_host_write_only_buffer    | SEGFAULT ||
| test_mem_host_write_only_subbuffer | SEGFAULT ||
| test_mem_host_no_access_buffer     | PASSED ||
| test_mem_host_no_access_subbuffer  | PASSED ||
| test_mem_host_read_only_image      | SKIPPED ||
| test_mem_host_write_only_image     | SKIPPED ||
| test_mem_host_no_access_image      | SKIPPED ||


### Headers (cl_typen) (headers/test_headers)
??

### Headers (cl.h standalone) (headers/test_cl_h)
PASSED

### Headers (cl_platform.h standalone) (headers/test_cl_platform_h)
PASSED

### Headers (cl_gl.h standalone) (headers/test_cl_gl_h)
PASSED (not supported)

### Headers (opencl.h standalone) (headers/test_opencl_h)
PASSED

### Headers (cl.h standalone C99) (headers/test_cl_h_c99)
PASSED

### Headers (cl_platform.h standalone C99) (headers/test_cl_platform_h_c99)
PASSED

### Headers (cl_gl.h standalone C99) (headers/test_cl_gl_h_c99)
PASSED (not supported)

### Headers (opencl.h standalone C99) (headers/test_opencl_h_c99)
PASSED

### OpenCL-GL Sharing (gl/test_gl)
not supported

### Select (select/test_select)
| Test name            | Status | Reason |
|----------------------|--------|--------|
| select_uchar_uchar   | FAILED | result, value mismatch, vector 2 |
| select_uchar_char    | FAILED | result, value mismatch, vector 2 |
| select_char_uchar    | FAILED | result, value mismatch, vector 2 |
| select_char_char     | FAILED | result, value mismatch, vector 3 |
| select_ushort_ushort | FAILED | result, value mismatch, vector 2 |
| select_ushort_short  | FAILED | result, value mismatch, vector 2 |
| select_short_ushort  | FAILED | result, value mismatch, vector 2 |
| select_short_short   |        | runs very long, hangs? |
| select_uint_uint     | FAILED | result, value mismatch, vector 3 |
| select_uint_int      | FAILED | result, value mismatch, vector 3 |
| select_int_uint      | FAILED | result, value mismatch, vector 3 |
| select_int_int       | FAILED | result, value mismatch, vector 3 |

### Contractions (contractions/contractions)
PASSED

### Math (math_brute_force/test_bruteforce)

| Test name                       | Status | Reason |
|---------------------------------|--------|--------|
| -l (link check only)            | crashes | corrupted doubly-linked list, preventSleep not supported |
| -w (Wimpy mode, only check few) | crashes | corrupted doubly-linked list, preventSleep not supported |

### Integer Ops (integer_ops/test_integer_ops)

| Test name                       | Status | Reason |
|---------------------------------|--------|--------|
| integer_clz                     | PASSED ||
| integer_hadd                    | PASSED ||
| integer_rhadd                   | PASSED ||
| integer_mul_hi                  | FAILED | value mismatch (only for short with one factor being SHORT_MIN) |
| integer_rotate                  | PASSED ||
| integer_clamp                   | PASSED ||
| integer_mad_sat                 | FAILED | value mismatch (intn, uintn only), does not saturate multiplication |
| integer_mad_hi                  | FAILED | value mismatch (only for short, int, uint) |
| integer_min                     | PASSED ||
| integer_max                     | PASSED ||
| integer_upsample                | PASSED ||
| integer_abs                     | PASSED ||
| integer_abs_diff                | PASSED ||
| integer_add_sat                 | FAILED | value mismatch (only for short, int only for saturation exceeded) |
| integer_sub_sat                 | FAILED | value mismatch (only for short, int test-cases; for int only for saturation exceeded) |
| integer_addAssign               | PASSED ||
| integer_subtractAssign          | PASSED ||
| integer_multiplyAssign          | PASSED ||
| integer_divideAssign            | FAILED | value mismatch (often for small numbers (0-2), actual result is negative) |
| integer_moduloAssign            | FAILED | value mismatch (char, short, ushort, int and uint test-cases) when high-order bit set (negative number) |
| integer_andAssign               | PASSED ||
| integer_orAssign                | PASSED ||
| integer_exclusiveOrAssign       | PASSED ||
| unary_ops_increment             | FAILED | value mismatch, compilation error for long types |
| unary_ops_decrement             | FAILED | value mismatch, compilation error for long types |
| unary_ops_full                  | FAILED | compilation error for long types |
| integer_mul24                   | PASSED ||
| integer_mad24                   | PASSED ||
| long_math                       | skipped ||
| long_logic                      | skipped ||
| long_shift                      | skipped ||
| long_compare                    | skipped ||
| ulong_math                      | skipped ||
| ulong_logic                     | skipped ||
| ulong_shift                     | skipped ||
| ulong_compare                   | skipped ||
| int_math                        | error | "+" passed, "double free or corruption" in "-" test |
| int_logic                       | SEGFAULT | in test code cleanup |
| int_shift
| int_compare
| uint_math
| uint_logic
| uint_shift
| uint_compare
| short_math
| short_logic
| short_shift
| short_compare
| ushort_math
| ushort_logic
| ushort_shift
| ushort_compare
| char_math
| char_logic
| char_shift
| char_compare
| uchar_math
| uchar_logic                     | error | "double free or corruption" in "&" test |
| uchar_shift
| uchar_compare
| popcount                        | PASSED ||
| quick_long_math                 | skipped ||
| quick_long_logic                | skipped ||
| quick_long_shift                | skipped ||
| quick_long_compare              | skipped ||
| quick_ulong_math                | skipped ||
| quick_ulong_logic               | skipped ||
| quick_ulong_shift               | skipped ||
| quick_ulong_compare             | skipped ||
| quick_int_math                  | FAILED | passes "+", "-", "\*", fails in "/" and "%" (only for int3) |
| quick_int_logic                 | PASSED ||
| quick_int_shift                 | PASSED ||
| quick_int_compare               | PASSED ||
| quick_uint_math                 | FAILED | passes "+", "-", "\*", fails in "/" and "%" (only for int3) |
| quick_uint_logic                | PASSED ||
| quick_uint_shift                | PASSED ||
| quick_uint_compare              | PASSED ||
| quick_short_math                | FAILED | passes "+", "-", "\*", fails in "/" and "%" (only for int3) |
| quick_short_logic               | PASSED ||
| quick_short_shift               | PASSED ||
| quick_short_compare             | PASSED ||
| quick_ushort_math               | FAILED | passes "+", "-", "\*", "/", "fails in "%" |
| quick_ushort_logic              | PASSED ||
| quick_ushort_shift              | PASSED ||
| quick_ushort_compare            | PASSED |
| quick_char_math                 | PASSED ||
| quick_char_logic                | PASSED ||
| quick_char_shift                | PASSED ||
| quick_char_compare              | PASSED ||
| quick_uchar_math                | PASSED ||
| quick_uchar_logic               | PASSED ||
| quick_uchar_shift               | PASSED ||
| quick_uchar_compare             | PASSED ||
| vector_scalar                   | FAILED | result value mismatch |


### Half Ops (half/Test_half)
PASSED, but has error with not enough space to allocate

### Conversions (conversions/test_conversions)
passes all (u)char tests, takes long for shorts

### Device partition (device_partition/test_device_partition)
SKIPPED

### Multiple device (multiple_device_context/test_multiples)

| Test name                             | Status | Reason |
|---------------------------------------|--------|--------|
| context_multiple_contexts_same_device |        | takes long, hangs? |
| context_two_contexts_same_device      | PASSED ||
| context_three_contexts_same_device    | PASSED ||
| context_four_contexts_same_device     | PASSED ||
| two_devices                           | SKIPPED | *no second device* |
| max_devices                           | PASSED | *single device* |
| hundred_queues                        | PASSED ||

### Vector alignment (vec_align/test_vecalign)

| Test name                   | Status | Reason |
|-----------------------------|--------|--------|
| vec_align_array             | FAILED | 64-bit parameter (long) |
| vec_align_struct            | FAILED | 64-bit parameter (long) |
| vec_align_packed_struct     | FAILED | 64-bit parameter (long) |
| vec_align_struct_arr        | FAILED | 64-bit parameter (long) |
| vec_align_packed_struct_arr | FAILED | 64-bit parameter (long) |


### Vector step (vec_step/test_vecstep)
corrupted double-linked list on exit/clean up
| Test name         | Status | Reason |
|-------------------|--------|--------|
| step_type         | PASSED ||
| step_var          | PASSED ||
| step_typedef_type | PASSED ||
| step_typedef_var  | PASSED ||

### SPIR IR (spir/test_spir)
Run with w32 option set

| Test name                | Status | Reason |
|--------------------------|--------|--------|
| api                      | FAILED ||
| api_double               | skipped ||
| atomics                  | PASSED ||
| basic                    | FAILED | "Invalid local type for memory area" for vstore_local (e.g. <16 x f32>*); "Memory copy with non-constant size is not yet supported" (async_copy_xxx errors); Unhandled value (literal 0) in code generator ("register - = register elem_num, bool 0 (setf)") (runs a lot of tests) |
| basic_double             | skipped ||
| commonfns                | PASSED ||
| commonfns_double         | skipped ||
| conversions              | FAILED | "LLVM ERROR: Unexpected end of file" (PASSED on emulator) (runs a lot of tests) |
| conversions_double       | skipped ||
| geometrics               | PASSED ||
| geometrics_double        | skipped ||
| half                     | FAILED | a lot of "Not normalized instruction found: xxx" for all vstore_half/vload_half |
| half_double              | skipped ||
| kernel_image_methods     | skipped ||
| images_kernel_read_write | skipped ||
| images_samplerlessRead   | skipped ||
| integer_ops              | FAILED | SEGFAULT in integer_mad_sat_char3 (runs a lot of tests) |
| math_brute_force         | FAILED | "Error parsing LLVM module: Corrupted bitcode!" in half_exp10_float8 |
| math_brute_force_double  | skipped ||
| printf                   | FAILED | "Not normalized instruction found" (printf function) |
| profiling                | skipped ||
| relationals              | FAILED | "Error parsing LLVM module: Corrupted bitcode!" in sample_test.relational_bitselect_ushort2 |
| relationals_double       | skipped ||
| select                   | PASSED ||
| select_double            | skipped ||
| vec_align                | PASSED ||
| vec_align_double         | skipped ||
| vec_step                 | PASSED ||
| vec_step_double          | skipped ||
| compile_and_link         | FAILED ||
| sampler_enumeration      | skipped ||
| enum_values              | skipped ||
| kernel_attributes        | FAILED | "expected work_group_size_hint(64,1,1) attribute not found" |
| binary_type              | FAILED | "binary type is 1 as opposed to 16609 which is the expected value" |
