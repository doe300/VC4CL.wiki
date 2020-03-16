Lists all [OpenCL CTS 1.2](https://github.com/KhronosGroup/OpenCL-CTS) test-cases and their status of support.
Entries without any status are still untested.

### Computeinfo (computeinfo/computeinfo)
| Test name            | Status | Reason |
|----------------------|--------|--------|
| computeinfo          | PASSED ||
| extended_versioning  | PASSED ||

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
| hiloeo                              | PASSED | *skipped long tests* |
| if                                  | PASSED ||
| sizeof                              | PASSED | *skipped long, image, sampler* |
| loop                                | PASSED ||
| pointer_cast                        | PASSED ||
| local_arg_def                       | FAILED | result value mismatch (PASSES on emulator, but has some arithmetic overflow, this could be the issue) |
| local_kernel_def                    | FAILED | result value mismatch (PASSES on emulator, but has some arithmetic overflow, this could be the issue) |
| local_kernel_scope                  | FAILED | "Local max validation failed!" |
| constant                            | PASSED ||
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
| barrier                             | FAILED | (arithmetic overflow on emulator) |
| wg_barrier                          | PASSED ||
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
| astype                              | PASSED ||
| async_copy_global_to_local          | PASSED ||
| async_copy_local_to_global          | PASSED ||
| async_strided_copy_global_to_local  | PASSED ||
| async_strided_copy_local_to_global  | PASSED ||
| prefetch                            | PASSED ||
| kernel_call_kernel_function         | PASSED ||
| host_numeric_constants              | PASSED ||
| kernel_numeric_constants            | PASSED ||
| kernel_limit_constants              | PASSED ||
| kernel_preprocessor_macros          | PASSED ||
| parameter_types                     | PASSED ||
| vector_creation                     | PASSED | *8-element vectors take a lot longer than 1,2 ,3 or 4 to compile (both optimizer and code-generation)* |
| vec_type_hint                       | PASSED ||
| kernel_memory_alignment_local       | PASSED ||
| kernel_memory_alignment_global      | PASSED ||
| kernel_memory_alignment_constant    | PASSED ||
| kernel_memory_alignment_private     | PASSED ||
| progvar_prog_scope_misc             | skipped ||
| progvar_prog_scope_uninit           | skipped ||
| progvar_prog_scope_init             | skipped ||
| progvar_func_scope                  | skipped ||
| global_work_offsets                 | PASSED ||
| get_global_offset                   | PASSED ||
| global_linear_id                    | skipped ||
| local_linear_id                     | skipped ||
| enqueued_local_size                 | skipped ||
| simple_read_image_pitch             | skipped ||
| simple_write_image_pitch            | skipped ||
| get_linear_ids                      | skipped ||
| rw_image_access_qualifier           | skipped ||


### API (api/test_api)
Run with work-size of 8

| Test name                           | Status | Reason |
|-------------------------------------|--------|--------|
| get_platform_info                   | PASSED ||
| get_sampler_info                    | skipped ||
| get_sampler_info_compatibility      | skipped ||
| get_command_queue_info              | skipped ||
| get_command_queue_info_compatibility| PASSED ||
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
| get_kernel_arg_info                 | FAILED | "ERROR: Bad type qualifier, kernel: "private_const_vector16_d", argument number: 6, expected "0x0", got "0x1"" |
| get_kernel_arg_info_compatibility   | FAILED | "ERROR: Bad type qualifier, kernel: "private_const_vector16_d", argument number: 6, expected "0x0", got "0x1"" |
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
| create_context_from_type            | PASSED ||
| platform_extensions                 | PASSED ||
| get_platform_ids                    | PASSED ||
| bool_type                           | PASSED ||
| repeated_setup_cleanup              | PASSED ||
| retain_queue_single                 | PASSED ||
| retain_queue_multiple               | PASSED ||
| retain_mem_object_single            | PASSED ||
| retain_mem_object_multiple          | PASSED ||
| retain_mem_object_set_kernel_arg    | PASSED ||
| min_data_type_align_size_alignment  | PASSED ||
| mem_object_destructor_callback      | PASSED ||
| null_buffer_arg                     | PASSED ||
| get_buffer_info                     | PASSED ||
| get_image2d_info                    | skipped ||
| get_image3d_info                    | skipped ||
| get_image1d_info                    | skipped ||
| get_image1d_array_info              | skipped ||
| get_image2d_array_info              | skipped ||
| queue_hint                          | PASSED ||
| queue_properties                    | PASSED ||
| sub_group_dispatch                  | skipped ||
| clone_kernel                        | skipped ||
| zero_sized_enqueue                  | skipped ||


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
| async_build                                            | PASSED ||
| options_build_optimizations                            | PASSED ||
| options_build_macro                                    | PASSED ||
| options_build_macro_existence                          | PASSED ||
| options_include_directory                              | PASSED ||
| options_denorm_cache                                   | PASSED ||
| preprocessor_define_udef                               | PASSED ||
| preprocessor_include                                   | PASSED ||
| preprocessor_line_error                                | PASSED ||
| preprocessor_pragma                                    | PASSED ||
| compiler_defines_for_extensions                        | PASSED ||
| image_macro                                            | PASSED ||
| simple_compile_only                                    | PASSED ||
| simple_static_compile_only                             | PASSED ||
| simple_extern_compile_only                             | PASSED ||
| simple_compile_with_callback                           | PASSED ||
| simple_embedded_header_compile                         | PASSED ||
| simple_link_only                                       | PASSED ||
| two_file_regular_variable_access                       | PASSED ||
| two_file_regular_struct_access                         | PASSED ||
| two_file_regular_function_access                       | PASSED ||
| simple_link_with_callback                              | PASSED ||
| simple_embedded_header_link                            | PASSED ||
| execute_after_simple_compile_and_link                  | PASSED ||
| execute_after_simple_compile_and_link_no_device_info   | PASSED ||
| execute_after_simple_compile_and_link_with_defines     | PASSED ||
| execute_after_simple_compile_and_link_with_callbacks   | PASSED ||
| execute_after_simple_library_with_link                 | PASSED ||
| execute_after_two_file_link                            | PASSED ||
| execute_after_embedded_header_link                     | PASSED ||
| execute_after_included_header_link                     | PASSED ||
| execute_after_serialize_reload_object                  | PASSED ||
| execute_after_serialize_reload_library                 | PASSED ||
| simple_library_only                                    | PASSED ||
| simple_library_with_callback                           | PASSED ||
| simple_library_with_link                               | PASSED ||
| two_file_link                                          | PASSED ||
| multi_file_libraries                                   | FAILED | hangs/deadlock at 128? in clLinkProgram?! |
| multiple_files                                         | FAILED | hangs/deadlock at 128? |
| multiple_libraries                                     | FAILED ||
| multiple_files_multiple_libraries                      | FAILED ||
| multiple_embedded_headers                              | FAILED | Unable to compile a simple program! (CL_COMPILE_PROGRAM_FAILURE), uses include path with subdirectories |
| program_binary_type                                    | FAILED | serialized CL_PROGRAM_BINARY_TYPE_LIBRARY is not deserialized as such |
| compile_and_link_status_options_log                    | FAILED | hangs/deadlock? |
| pragma_unroll                                          | skipped | *OpenCL 2.0 feature* |

### Common Functions (commonfns/test_commonfns)
Run with work-size of 8

| Test name       | Status | Reason |
|-----------------|--------|--------|
| clamp           | PASSED ||
| degrees         | PASSED | *issues messages for mismatches, even if < the limit of 2 ULP, but still passes* |
| fmax            | PASSED ||
| fmaxf           | PASSED ||
| fmin            | PASSED ||
| fminf           | PASSED ||
| max             | PASSED ||
| maxf            | PASSED ||
| min             | PASSED ||
| minf            | PASSED ||
| mix             | PASSED ||
| radians         | PASSED | *issues messages for mismatches, even if < the limit of 2 ULP, but still passes* |
| step            | PASSED ||
| stepf           | PASSED ||
| smoothstep      | PASSED ||
| smoothstepf     | PASSED ||
| sign            | PASSED ||


### Geometric Functions (geometrics/test_geometrics)
Run with work-size of 8

| Test name             | Status | Reason |
|-----------------------|--------|--------|
| geom_cross            | FAILED | "Creating output array failed!" with 64MB GPU memory, tries to allocate multiple 16MB buffers |
| geom_dot              | PASSED ||
| geom_distance         | FAILED | value mismatch (-Inf instead of 2^63 for first vector very large and second vector zero) |
| geom_fast_distance    | PASSED ||
| geom_length           | FAILED | value mismatch (-Inf instead of 2^63 for very large values) |
| geom_fast_length      | PASSED ||
| geom_normalize        | PASSED ||
| geom_fast_normalize   | PASSED ||


### Relationals (relationals/test_relationals)
Run with work-size of 8

| Test name                       | Status | Reason |
|---------------------------------|--------|--------|
| relational_any                  | PASSED ||
| relational_all                  | PASSED ||
| relational_bitselect            | PASSED ||
| relational_select_signed        | PASSED ||
| relational_select_unsigned      | FAILED | result mismatch (uint vectors) |
| relational_isequal              | PASSED ||
| relational_isnotequal           | PASSED ||
| relational_isgreater            | PASSED ||
| relational_isgreaterequal       | PASSED ||
| relational_isless               | PASSED ||
| relational_islessequal          | PASSED ||
| relational_islessgreater        | PASSED ||
| shuffle_copy                    | FAILED | compilation error (uchar3 -> uchar3, uchar4 -> uchar4, etc.!), runs long |
| shuffle_function_call           | FAILED | value mismatch (only uchar3 -> uchar3!), runs long |
| shuffle_array_cast              | FAILED | value mismatch (to higher vectors, e.g. char2 -> char3, char3-> char4), register association error |
| shuffle_built_in                | PASSED ||
| shuffle_built_in_dual_input     | FAILED | value mismatch (char16 -> char2), compilation error (verification, writing to source of vector rotation in previous instruction)  |

### Thread Dimensions (thread_dimensions/test_thread_dimensions)
Run with work-size of 8
NOTE: There is an error in the CTS source, which is fixed in master (for OpenCL 2.0+)
NOTE: Skips some tests for not finding "cl_khr_global_int32_base_atomics" device extension, but it is reported and correctly found by other tests ...

| Test name                       | Status | Reason |
|---------------------------------|--------|--------|
| quick_1d_explicit_local         | FAILED | *runs a lot of work-items* |
| quick_2d_explicit_local         | FAILED ||
| quick_3d_explicit_local         | FAILED ||
| quick_1d_implicit_local         | PASSED ||
| quick_2d_implicit_local         | FAILED ||
| quick_3d_implicit_local         | FAILED ||
| full_1d_explicit_local
| full_2d_explicit_local
| full_3d_explicit_local
| full_1d_implicit_local
| full_2d_implicit_local
| full_3d_implicit_local

### Atomics (atomics/test_atomics)
NOTE: Skips some tests for not finding "cl_khr_global_int32_base_atomics" device extension, but it is reported and correctly found by other tests ...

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

### C11 Atomics (c11_atomics/test_c11_atomics)
SKIPPED, OpenCL 2.0 feature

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
| test_userevents                                                    | FAILED | "clGetEventInfo 0 returned wrong status before user event" + hangs right after! |
| callbacks                                                          | PASSED ||
| callbacks_simultaneous                                             | PASSED ||
| userevents_multithreaded                                           | PASSED ||

### Allocations (allocations/test_allocations)
NOTE: Hangs/Fails afterwards with terminate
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
| sub_buffers_read_write                  | FAILED | "Validation failure outside of a sub-buffer! (Shouldn't be possible, but it happened" |
| sub_buffers_read_write_dual_devices     | skipped ||
| sub_buffers_overlapping                 | PASSED ||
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
| test_mem_host_read_only_subbuffer  | PASSED ||
| test_mem_host_write_only_buffer    | PASSED ||
| test_mem_host_write_only_subbuffer | PASSED ||
| test_mem_host_no_access_buffer     | PASSED ||
| test_mem_host_no_access_subbuffer  | PASSED ||
| test_mem_host_read_only_image      | SKIPPED ||
| test_mem_host_write_only_image     | SKIPPED ||
| test_mem_host_no_access_image      | SKIPPED ||

### Select (select/test_select)
Selection tests (e.g. select_short_short) seem to be a very good benchmark,
since they highly utilize the QPU and TMU. All tests run very long, since they
test the whole range of possible values!
NOTE: Completely hangs, so not even the reboot command works anymore!

| Test name            | Status | Reason |
|----------------------|--------|--------|
| select_uchar_uchar   | FAILED | runs very very long (aborted after 45min) |
| select_uchar_char    | FAILED | result, value mismatch, vector 2 |
| select_char_uchar    | FAILED | result, value mismatch, vector 2 |
| select_char_char     | FAILED | result, value mismatch, vector 3 |
| select_ushort_ushort | FAILED | result, value mismatch, vector 2 at index 0 |
| select_ushort_short  | FAILED | result, value mismatch, vector 2 |
| select_short_ushort  | FAILED | result, value mismatch, vector 2 |
| select_short_short   | FAILED | runs a lot longer than the other tests! result value mismatch for vector 1 at index 0x36300 (and value -1) |
| select_uint_uint     | FAILED | result, value mismatch, vector 3 |
| select_uint_int      | FAILED | result, value mismatch, vector 3 |
| select_int_uint      | FAILED | result, value mismatch, vector 3 |
| select_int_int       | FAILED | result, value mismatch, vector 3 |
| select_float_uint    |
| select_float_int     |
| select_ulong_ulong   |
| select_ulong_long    |
| select_long_ulong    |
| select_long_long     |
| select_double_ulong  |
| select_double_long   |


### Contractions (contractions/contractions)
| Test name             | Status | Reason |
|-----------------------|--------|--------|
| contractions_float_0  | PASSED ||
| contractions_float_1  | PASSED ||
| contractions_float_2  | PASSED ||
| contractions_float_3  | PASSED ||
| contractions_float_4  | PASSED ||
| contractions_float_5  | PASSED ||
| contractions_float_6  | PASSED ||
| contractions_float_7  | PASSED ||
| contractions_double_0 | skipped ||
| contractions_double_1 | skipped ||
| contractions_double_2 | skipped ||
| contractions_double_3 | skipped ||
| contractions_double_4 | skipped ||
| contractions_double_5 | skipped ||
| contractions_double_6 | skipped ||
| contractions_double_7 | skipped ||

### Math (math_brute_force/test_bruteforce)

| Test name                       | Status | Reason |
|---------------------------------|--------|--------|
| -l (link check only)            | crashes | race condition changing logger for multi-threaded runs (disable with -m), emulator uses huge amounts of memory for "fma" test, native runs long/hangs on ldexp test *preventSleep not supported* |
| -w (Wimpy mode, only check few) | crashes | corrupted doubly-linked list, preventSleep not supported |
| (full)                          ||

### Integer Ops (integer_ops/test_integer_ops)

| Test name                       | Status | Reason |
|---------------------------------|--------|--------|
| integer_clz                     | PASSED ||
| integer_ctz                     | skipped ||
| integer_hadd                    | PASSED ||
| integer_rhadd                   | PASSED ||
| integer_mul_hi                  | PASSED ||
| integer_rotate                  | PASSED ||
| integer_clamp                   | PASSED ||
| integer_mad_sat                 | PASSED ||
| integer_mad_hi                  | PASSED ||
| integer_min                     | PASSED ||
| integer_max                     | PASSED ||
| integer_upsample                | PASSED ||
| integer_abs                     | PASSED ||
| integer_abs_diff                | PASSED ||
| integer_add_sat                 | FAILED | value mismatch (int test-cases; only for saturation exceeded) |
| integer_sub_sat                 | FAILED | value mismatch (int test-cases; only for saturation exceeded) |
| integer_addAssign               | PASSED ||
| integer_subtractAssign          | PASSED ||
| integer_multiplyAssign          | PASSED ||
| integer_divideAssign            | FAILED | value mismatch (often for small numbers (0-2), actual result is negative) |
| integer_moduloAssign            | PASSED ||
| integer_andAssign               | PASSED ||
| integer_orAssign                | PASSED ||
| integer_exclusiveOrAssign       | PASSED ||
| unary_ops_increment             | PASSED ||
| unary_ops_decrement             | PASSED ||
| unary_ops_full                  | PASSED ||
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


### Half Ops (half/test_half)
| Test name             | Status | Reason |
|-----------------------|--------|--------|
| vload_half            | FAILED | compilation error, vload_half/vstore_half functions not implemented |
| vloada_half
| vstore_half
| vstorea_half
| vstore_half_rte
| vstorea_half_rte
| vstore_half_rtz
| vstorea_half_rtz
| vstore_half_rtp
| vstorea_half_rtp
| vstore_half_rtn
| vstorea_half_rtn
| roundTrip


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
| vec_align_array             | PASSED | *runs long* |
| vec_align_struct            | FAILED | *runs very long* |
| vec_align_packed_struct     | FAILED | *runs very long* |
| vec_align_struct_arr        | FAILED | *runs very long* |
| vec_align_packed_struct_arr | FAILED | TODO retest, clCreateArray failed for output, 64-bit parameter (long) |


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
| api                      | FAILED | Subtests: "const_vector3_d" in clSetKernelArg, "LLVM ERROR: Unexpected end of file" |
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

### SPIR-V (spirv_new/test_spirv_new)
| Test name                             | Status | Reason |
|---------------------------------------|--------|--------|
| ext_cl_khr_spirv_no_integer_wrap_decoration_fadd_int
| ext_cl_khr_spirv_no_integer_wrap_decoration_fsub_int
| ext_cl_khr_spirv_no_integer_wrap_decoration_fmul_int
| ext_cl_khr_spirv_no_integer_wrap_decoration_fshiftleft_int
| ext_cl_khr_spirv_no_integer_wrap_decoration_fnegate_int
| ext_cl_khr_spirv_no_integer_wrap_decoration_fadd_uint
| ext_cl_khr_spirv_no_integer_wrap_decoration_fsub_uint
| ext_cl_khr_spirv_no_integer_wrap_decoration_fmul_uint
| ext_cl_khr_spirv_no_integer_wrap_decoration_fshiftleft_uint
| decorate_restrict                         |
| decorate_aliased                          |
| decorate_alignment                        |
| decorate_constant                         |
| decorate_cpacked                          |
| decorate_saturated_conversion_char        |
| decorate_saturated_conversion_uchar       |
| decorate_saturated_conversion_short       |
| decorate_saturated_conversion_ushort      |
| decorate_saturated_conversion_int         |
| decorate_saturated_conversion_uint        |
| decorate_volatile                         |
| decorate_coherent                         |
| decorate_nonwritable                      |
| decorate_nonreadable                      |
| decorate_fp_rounding_mode_rte_float_int   |
| decorate_fp_rounding_mode_rtz_float_int   |
| decorate_fp_rounding_mode_rtp_float_int   |
| decorate_fp_rounding_mode_rtn_float_int   |
| decorate_fp_rounding_mode_rte_double_long |
| decorate_fp_rounding_mode_rtz_double_long |
| decorate_fp_rounding_mode_rtp_double_long |
| decorate_fp_rounding_mode_rtn_double_long |
| linkage_export_function_compile           |
| linkage_import_function_compile           |
| linkage_import_function_link              |
| op_atomic_inc_global                      |
| op_atomic_dec_global                      |
| op_label_simple                           |
| op_branch_simple                          |
| op_unreachable_simple                     |
| op_branch_conditional                     |
| op_branch_conditional_weighted            |
| op_composite_construct_int4               |
| op_composite_construct_struct             |
| op_constant_true_simple                   |
| op_constant_false_simple                  |
| op_constant_int_simple                    |
| op_constant_uint_simple                   |
| op_constant_char_simple                   |
| op_constant_uchar_simple                  |
| op_constant_ushort_simple                 |
| op_constant_long_simple                   |
| op_constant_ulong_simple                  |
| op_constant_short_simple                  |
| op_constant_float_simple                  |
| op_constant_double_simple                 |
| op_constant_int4_simple                   |
| op_constant_int3_simple                   |
| op_constant_struct_int_float_simple       |
| op_constant_struct_int_char_simple        |
| op_constant_struct_struct_simple          |
| op_constant_half_simple                   |
| op_copy_int_simple                        |
| op_copy_uint_simple                       |
| op_copy_char_simple                       |
| op_copy_uchar_simple                      |
| op_copy_ushort_simple                     |
| op_copy_long_simple                       |
| op_copy_ulong_simple                      |
| op_copy_short_simple                      |
| op_copy_float_simple                      |
| op_copy_double_simple                     |
| op_copy_int4_simple                       |
| op_copy_int3_simple                       |
| op_copy_struct_int_float_simple           |
| op_copy_struct_int_char_simple            |
| op_copy_struct_struct_simple              |
| op_copy_half_simple                       |
| op_fadd_float_regular                     |
| op_fsub_float_regular                     |
| op_fmul_float_regular                     |
| op_fdiv_float_regular                     |
| op_frem_float_regular                     |
| op_fmod_float_regular                     |
| op_fadd_float_fast                        |
| op_fsub_float_fast                        |
| op_fmul_float_fast                        |
| op_fdiv_float_fast                        |
| op_frem_float_fast                        |
| op_fmod_float_fast                        |
| op_fadd_double_regular                    |
| op_fsub_double_regular                    |
| op_fmul_double_regular                    |
| op_fdiv_double_regular                    |
| op_frem_double_regular                    |
| op_fmod_double_regular                    |
| op_fadd_double_fast                       |
| op_fsub_double_fast                       |
| op_fmul_double_fast                       |
| op_fdiv_double_fast                       |
| op_frem_double_fast                       |
| op_fmod_double_fast                       |
| op_fadd_float4_regular                    |
| op_fsub_float4_regular                    |
| op_fmul_float4_regular                    |
| op_fdiv_float4_regular                    |
| op_frem_float4_regular                    |
| op_fmod_float4_regular                    |
| op_fadd_float4_fast                       |
| op_fsub_float4_fast                       |
| op_fmul_float4_fast                       |
| op_fdiv_float4_fast                       |
| op_frem_float4_fast                       |
| op_fmod_float4_fast                       |
| op_fadd_double2_regular                   |
| op_fsub_double2_regular                   |
| op_fmul_double2_regular                   |
| op_fdiv_double2_regular                   |
| op_frem_double2_regular                   |
| op_fmod_double2_regular                   |
| op_fadd_double2_fast                      |
| op_fsub_double2_fast                      |
| op_fmul_double2_fast                      |
| op_fdiv_double2_fast                      |
| op_frem_double2_fast                      |
| op_fmod_double2_fast                      |
| op_fadd_half_regular                      |
| op_fsub_half_regular                      |
| op_fmul_half_regular                      |
| op_fdiv_half_regular                      |
| op_frem_half_regular                      |
| op_fmod_half_regular                      |
| op_fadd_half_fast                         |
| op_fsub_half_fast                         |
| op_fmul_half_fast                         |
| op_fdiv_half_fast                         |
| op_frem_half_fast                         |
| op_fmod_half_fast                         |
| function_none                             |
| function_inline                           |
| function_noinline                         |
| function_pure                             |
| function_const                            |
| function_pure_ptr                         |
| op_lifetime_simple                        |
| op_loop_merge_branch_none                 |
| op_loop_merge_branch_unroll               |
| op_loop_merge_branch_dont_unroll          |
| op_loop_merge_branch_conditional_none     |
| op_loop_merge_branch_conditional_unroll   |
| op_loop_merge_branch_conditional_dont_unroll |
| op_neg_float                              |
| op_neg_double                             |
| op_neg_int                                |
| op_neg_long                               |
| op_not_int                                |
| op_not_long                               |
| op_neg_short                              |
| op_not_short                              |
| op_neg_float4                             |
| op_neg_int4                               |
| op_not_int4                               |
| op_type_opaque_simple                     |
| op_phi_2_blocks                           |
| op_phi_3_blocks                           |
| op_phi_4_blocks                           |
| op_selection_merge_if_none                |
| op_selection_merge_if_flatten             |
| op_selection_merge_if_dont_flatten        |
| op_selection_merge_swith_none             |
| op_selection_merge_swith_flatten          |
| op_selection_merge_swith_dont_flatten     |
| op_undef_true_simple                      |
| op_undef_false_simple                     |
| op_undef_int_simple                       |
| op_undef_uint_simple                      |
| op_undef_char_simple                      |
| op_undef_uchar_simple                     |
| op_undef_ushort_simple                    |
| op_undef_long_simple                      |
| op_undef_ulong_simple                     |
| op_undef_short_simple                     |
| op_undef_float_simple                     |
| op_undef_double_simple                    |
| op_undef_int4_simple                      |
| op_undef_int3_simple                      |
| op_undef_struct_int_float_simple          |
| op_undef_struct_int_char_simple           |
| op_undef_struct_struct_simple             |
| op_undef_half_simple                      |
| op_vector_int4_extract                    |
| op_vector_float4_extract                  |
| op_vector_long2_extract                   |
| op_vector_double2_extract                 |
| op_vector_char16_extract                  |
| op_vector_int4_insert                     |
| op_vector_float4_insert                   |
| op_vector_long2_insert                    |
| op_vector_double2_insert                  |
| op_vector_char16_insert                   |
| op_vector_times_scalar_float              |
| op_vector_times_scalar_double             |


### Device execution (device_execution/test_device_execution)
SKIPPED, OpenCL 2.0 feature

### Device timer (device_timer/test_device_timer)
SKIPPED, OpenCL 2.1 feature

### Generic address space (generic_address_space/test_generic_address_space)
SKIPPED, OpenCL 2.0 feature


### Non Uniform Workgroup (non_uniform_work_group/test_non_uniform_work_group)
SKIPPED, OpenCL 2.0 feature


### Pipes (pipes/test_pipes)
SKIPPED, OpenCL 2.0 feature

### Subgroups (subgroups/test_subgroups)
SKIPPED

### Workgroups (workgroups/test_workgroups)
SKIPPED, OpenCL 2.0 feature
