# FOL Module & API Index

This index lists the exported (`[exp]`) types, constants, functions (`fun`), and procedures (`pro`) across all eight modules of `libluna` (`src/`). When imported from another FOL package via `use libluna: loc = {".../src"};`, symbols are accessed as `libluna::<module>::<symbol>`.

---

## `host` (`src/host/lib.fol`)

- **Types:** `FileRead` (`{ bytes: vec[u8], over: bol, error: str }`)
- **Functions & Procedures:**
  - `pro read_limited(path: str, limit: int): FileRead`
  - `fun is_inside(root: str, target: str): bol`
  - `pro resolve_inside(root: str, relative: str): str`

---

## `value` (`src/value/`)

### Core Values, Errors & Metamethods (`lib.fol`)
- **Types:**
  - `Value` (`ent`: `Nil`, `Bool(bol)`, `Int(int)`, `Float(flt)`, `Str(int)`, `Table(int)`, `Closure(int)`, `Native(int)`, `Thread(int)`, `UserData(int)`)
  - `Constant` (`ent`: `Nil`, `Bool(bol)`, `Int(int)`, `Float(flt)`, `Str(int)`)
  - `LuaErr` (`{ kind, val, msg, chunk, line, column, exit_code, trace }`)
- **Constants:**
  - Error kinds: `ERR_LUA`, `ERR_SYNTAX`, `ERR_EOF`, `ERR_FUEL`, `ERR_MEMORY`, `ERR_EXIT`
  - Metamethod IDs: `MM_INDEX` .. `MM_MODE`, `MM_COUNT` (`29`)
- **Functions:**
  - `make_err_msg`, `make_err_val`, `make_err_syntax`, `make_err_syntax_at`, `make_err_fuel`, `make_err_memory`, `make_err_exit`
  - `is_nil`, `is_truthy`, `type_name`, `const_to_value`, `rawequal_scalar`
  - `meta_name`, `meta_verb`, `meta_is_bitwise`

### Opcodes (`opcode.fol`)
- **Types:** `Opcode` (46 variants), `Op`, `UpValDesc`, `DebugLocal`
- **Constants:** `OP_MOVE` (`0`) .. `OP_BNOT` (`45`), `VAR_MULTI` (`-1`)
- **Functions:** `int_to_opcode`, `opcode_to_int`, `make_op`, `make_op_rk`, `flt_neg`

### Numerics (`num.fol`)
- **Constants:** `INT_MAX`, `MAX_STRING_LEN`
- **Functions:** `int_min`, `pos_inf`, `neg_inf`, `canonical_nan`, `normalize_nan`, `flt_to_exact_int`, `cmp_int_float`, `int_floor_div`, `int_floor_mod`, `flt_floor_mod`, `int_shl`, `int_shr`, `try_parse_dec_int`, `try_parse_hex_int`, `try_parse_hex_float`, `try_parse_dec_float`, `parse_lua_number`, `parse_lua_int_base`, `format_lua_float`

### Bytes (`bytes.fol`)
- **Functions & Procedures:** `to_u8`, `u8_to_int`, `bytes_from_str`, `bytes_eq`, `bytes_cmp`, `bytes_concat`, `bytes_slice`, `bytes_push_str`, `bytes_push_vec`, `bytes_to_str_lossy`, `is_ascii_space`, `is_ascii_digit`, `is_ascii_alpha`, `is_ascii_alnum`, `hex_digit_val`, `base36_digit_val`, `int_to_hex`

---

## `heap` (`src/heap/`)

### VM State & Strings (`lib.fol`)
- **Types:** `Vm`, `LuaString`, `TableEntry`, `LuaTable`, `Proto`, `UpValue`, `Closure`, `NativeCb`, `TbcSlot`, `CallFrame`, `LuaThread`, `UserData`, `FinalizerEntry`, `RecordedDecl`, `SourceSite`, `DataLimits`, `HostLimits`, `EventCallback`, `ModuleSource`, `PackageConfig`
- **Constants:**
  - `DEFAULT_MAX_CALL_DEPTH` (`100000`), `MAX_META_CHAIN` (`2000`), `SHORT_STR_MAX` (`40`), `CONT_REQUIRE` (`1000`)
  - Weak modes: `WEAK_NONE`, `WEAK_K`, `WEAK_V`, `WEAK_KV`
  - Thread states: `THREAD_SUSPENDED`, `THREAD_RUNNING`, `THREAD_NORMAL`, `THREAD_DEAD`
  - Frame kinds: `FRAME_LUA` .. `FRAME_REQUIRE_CONT` (15 total)
  - UserData kinds: `UD_CUSTOM`, `UD_FILE`, `UD_PIPE`, `UD_UPVAL_ID`, `UD_FUNC_CURSOR`
  - GC requests: `GC_REQ_NONE`, `GC_REQ_COLLECT`, `GC_REQ_STOP`, `GC_REQ_RESTART`, `GC_REQ_STEP`
- **Functions & Procedures:**
  - `pro new_vm(): Vm`
  - `fun default_data_limits(): DataLimits`, `fun default_host_limits(): HostLimits`, `fun restricted_package(): PackageConfig`, `fun default_frame(): CallFrame`
  - `pro charge_mem`, `fun bucket_index`, `fun lookup_interned_str`, `pro intern_bytes`, `pro intern_str`, `fun str_len`, `fun str_to_str`, `fun str_eq`, `fun rawequal_val`, `fun str_eq_bytes`, `fun str_cmp`

### Object Allocators & Freezing (`objects.fol`)
- **Procedures & Functions:**
  - `table_new`, `proto_new`, `upvalue_new_closed`, `upvalue_get_open`, `close_upvalues_from`, `upvalue_get`, `upvalue_set`, `closure_new`, `native_new`, `thread_new`, `thread_ensure_stack`, `userdata_new`, `register_finalizer`
  - `deep_freeze`, `set_global_str`, `set_field_str`, `register_native`, `release_loading`
  - `empty_marked`, `is_marked_list`, `is_marked_map`

### Tables (`table.fol`)
- **Types:** `NextPair`
- **Functions & Procedures:** `hash_value`, `normalize_key`, `normalize_lookup_key`, `table_raw_get`, `table_raw_get_str`, `table_raw_get_cstr`, `table_raw_set`, `table_raw_len`, `table_next`, `table_clear`, `table_set_metatable`, `functional_key_rank`, `compare_keys_functional`, `table_sorted_keys_functional`

### Garbage Collector (`gc.fol`)
- **Procedures:** `gc_collect(vm)`, `gc_maybe_collect(vm)`

---

## `compiler` (`src/compiler/`)

- **`lexer.fol`:** `Token`, `TOK_EOF` .. `TOK_DOTS`, `pro tokenize(src, chunk)`, `pro encode_lua_utf8(dst, cp)`
- **`parser.fol`:** `MAX_PARSE_DEPTH` (`120`), `ATTR_NONE`/`ATTR_CONST`/`ATTR_CLOSE`, `EXPR_*`, `STMT_*`, `TFIELD_*`, `TableField`, `IfBranch`, `FuncDef`, `ExprNode`, `StmtNode`, `BlockNode`, `Ast`, `pro parse_chunk(src, chunk)`
- **`codegen.fol`:** `MAX_REGS` (`256`), `VAR_LOCAL`/`VAR_UPVAL`/`VAR_GLOBAL`, `pro compile_source_proto(vm, src, chunk_name)`, `pro load_chunk(vm, src, chunk_name, mode, env_val)`
- **`dump.fol`:** `DUMP_VERSION` (`1`), `MAX_DUMP_DEPTH` (`120`), `MAX_DUMP_ITEMS` (`1048576`), `pro dump_proto(vm, pid, strip)`, `pro undump_proto(vm, src)`

---

## `vm` (`src/vm/`)

- **`exec.fol`:**
  - `pro vm_run(vm, dispatch): vec[Value] / LuaErr`
  - `pro run_callable(vm, fn_val, args, dispatch): vec[Value] / LuaErr`
  - `pro run_closure(vm, closure_id, args, dispatch): vec[Value] / LuaErr`
- **`helpers.fol`:**
  - `NativeOutcome` (`Returned`, `PushedFrame`, `Yielded`, `SwitchedThread`, `Raise`, `Exit`)
  - `ResolvedCall`, `CONT_STORE_ONE` .. `CONT_IPAIRS_CHECK`
  - `emit_stdout`, `emit_stderr`, `emit_warning`, `format_short_src`, `frame_current_line`, `get_error_location`, `build_traceback`, `resolve_callable`, `push_call_frame`, `deliver_results`, `has_tbc_from`, `step_close_tbc`
- **`meta.fol`:**
  - `MetaCallInfo`, `MetaOutcome`, `LeOutcome`
  - `get_metatable_id`, `get_meta_field`, `coerce_numeric`, `coerce_float`, `coerce_float_or`, `coerce_int_strict`, `coerce_int_loose`, `value_to_string_raw`, `value_to_concat_bytes`
  - `meta_index`, `meta_newindex`, `meta_arith`, `meta_bitwise`, `meta_unm`, `meta_bnot`, `meta_len`, `meta_eq`, `meta_lt`, `meta_le`, `meta_concat2`

---

## `stdlib` (`src/stdlib/`)

- **Registry & Loaders (`lib.fol`, module files):**
  - Constants: `NK_BASE` .. `NK_EVENT`
  - Loaders: `load_base`, `load_coroutine`, `load_string`, `load_table`, `load_math`, `load_utf8`, `load_os`, `load_io`, `load_package`, `load_package_with`, `load_debug`
  - Grouped loaders: `load_pure_core`, `load_core`, `load_full`, `try_load_core`, `try_load_io`, `try_load_os`, `try_load_debug`, `try_load_package`, `try_load_package_with`
  - Constructors & runners: `new_core_vm`, `new_full_vm`, `run_lua_source`, `dispatch_stdlib`
  - Native arg/return helpers: `arg_at`, `arg_type_desc`, `check_int_arg`, `opt_int_arg`, `check_flt_arg`, `check_str_bytes_arg`, `check_str_arg`, `check_table_arg`, `ret_vals`, `ret_one`, `ret_two`, `ret_none`, `ret_err`
- **Embedding & Events (`embed.fol`):**
  - Types: `FuelCall`, `EventResult`
  - Calls: `call_value`, `call_with_fuel`, `execute_with_fuel`
  - Events: `event_register`, `event_unregister`, `event_clear`, `event_clear_all`, `event_count`, `event_total`, `event_emit`, `event_emit_with_fuel`, `event_install`

---

## `functional` (`src/functional/`)

- **Data Arena & JSON/Canonical Codecs (`data.fol`):**
  - Constants: `DATA_NIL` .. `DATA_MAP`
  - Types: `DataPair`, `DataNode`, `DataStore`, `DataErr`, `DataBudget`
  - Constructors & accessors: `new_data_store`, `make_data_err`, `format_data_err`, `data_add_nil`, `data_add_bool`, `data_add_int`, `data_add_float`, `data_add_bytes`, `data_add_str`, `data_add_list`, `data_add_map`, `data_cmp_keys`, `data_clone_into`, `data_get_field`, `data_as_utf8`, `describe_data_key`, `data_nav_attr`
  - Conversions & codecs: `data_from_value`, `data_from_value_with_limits`, `data_to_value`, `data_to_value_with_limits`, `data_canonical`, `data_canonical_with_limits`, `data_from_canonical`, `data_from_canonical_with_limits`, `json_quote_str`, `data_to_json`, `data_to_json_with_limits`, `data_from_json`, `data_from_json_with_limits`
- **TOML / YAML / INI Codecs (`formats.fol`):**
  - `data_to_toml`, `data_to_toml_with_limits`, `data_from_toml`, `data_from_toml_with_limits`, `data_to_yaml`, `data_to_yaml_with_limits`, `data_to_ini`, `data_to_ini_with_limits`
- **Manifest & Hashing (`files.fol`):**
  - Constant: `FILES_MANIFEST` (`".luna-files.json"`)
  - Types: `Written`, `FileHashEntry`
  - Functions & Procedures: `content_hash_bytes`, `content_hash_str`, `write_files`
- **Embedded Sources (`embedded.fol`):**
  - `functional_lib_lua()`, `functional_definitions_lua()`
- **LuaLS Stub Builder (`luals.fol`):**
  - Types: `ParamSpec`, `ReturnSpec`, `FnSpec`, `LuaLs`
  - Functions & Procedures: `fn_spec`, `fn_spec_doc`, `fn_spec_param`, `fn_spec_optional_param`, `fn_spec_param_doc`, `fn_spec_vararg`, `fn_spec_returns`, `fn_spec_returns_doc`, `infer_lua_type`, `luals_new`, `luals_doc`, `luals_function`, `luals_value`, `luals_data_value`, `luals_render`
- **Sandbox, API & Evaluation (`eval.fol`):**
  - Constants: `AK_RECORD`, `AK_RETURNING`, `AK_VALUE`
  - Types: `ApiEntry`, `Api`, `EvalOptions`, `Evaluated`, `Diagnostic`
  - API builders: `api_new`, `api_doc`, `api_record`, `api_record_with`, `api_returning`, `api_returning_with`, `api_value`, `api_value_with`, `api_definitions`, `api_describe`
  - Evaluation & diagnostics: `default_eval_options`, `environment_over`, `format_site`, `dispatch_functional`, `new_functional_vm`, `eval_diagnostic`, `evaluate`

---

## `app` (`src/app/lib.fol`)

- **Constants:** `VERSION` (`"0.9.0"`)
- **Functions & Procedures:** `version_text()`, `help_text()`, `run_cli(args)`
