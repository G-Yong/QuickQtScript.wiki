Welcome to the QuickQtScript wiki!

# 1.针对QuickJS源码的修改
由于QuickJS开放出来的接口不能满足实现QtScript的所有功能，我们必须对其进行一定程度的修改（增加代码）。
目前主要是对[quickjs.c](https://github.com/G-Yong/QuickQtScript/blob/main/src/QScriptEngine/quickjs/quickjs.c)文件进行修改。
以下是对其修改的简要说明，详情请直接查看源码。

## 1.1.增加程序实时运行位置回调函数
### 1.1.1.修改`struct JSContext`
在quickjs.c中的`490`行左右增加以下代码
```cpp
    // 添加的回调函数
    int (*operation_changed)(uint8_t op,
                             const char *filename,
                             const char *funcname,
                             int line,
                             int col,
                             void *opaque
                             );
    void *oc_opaque;
```

### 1.1.2.修改`JS_CallInternal`
在quickjs.c中的`16357`行左右增加以下代码
```cpp
        // 添加的代码
        {
            if (b && ctx->operation_changed != NULL) {
                int col_num = 0;
                int line_num = -1;
                const char *filename = NULL;
                const char *funcname = NULL;

                uint32_t pc_index = (uint32_t)(pc - b->byte_code_buf);
                // 尝试定位精确行号：优先使用 pc2line 表，其次向后查找最近的 OP_source_loc
                if (b->pc2line_buf) {
                    line_num = find_line_num(ctx, b, pc_index, &col_num);
                }
                filename = b->filename  ? JS_AtomToCString(ctx, b->filename) : NULL;
                funcname = b->func_name ? JS_AtomToCString(ctx, b->func_name) : NULL;

                int ret = 0;
                ret = ctx->operation_changed(*pc, filename, funcname, line_num, col_num, ctx->oc_opaque);
                if (filename) {
                    // fprintf(stderr, "op:%d %d at %s %s:%d:%d\n", *pc, OP_return, funcname, filename, line_num, col_num);
                    JS_FreeCString(ctx, filename);
                    JS_FreeCString(ctx, funcname);
                }

                if(ret != 0)
                {
                    goto exception;
                }
            }
        }
```
### 1.1.3.修改`js_parse_var`
在26466行到26508行的关键位置添加emit_source_loc(s);
```cpp
if (s->token.val == '=') {
                if (next_token(s))
                    goto var_error;
                if (tok == TOK_VAR) {
                    /* Must make a reference for proper `with` semantics */
                    int opcode, scope, label;
                    JSAtom name1;

                    /* record source location for the assignment so debugger
                       can map this bytecode to the correct source line */
                    emit_source_loc(s);

                    emit_op(s, OP_scope_get_var);
                    emit_atom(s, name);
                    emit_u16(s, fd->scope_level);
                    if (get_lvalue(s, &opcode, &scope, &name1, &label, NULL, false, '=') < 0)
                        goto var_error;
                    if (js_parse_assign_expr2(s, parse_flags)) {
                        JS_FreeAtom(ctx, name1);
                        goto var_error;
                    }
                    set_object_name(s, name);
                    put_lvalue(s, opcode, scope, name1, label,
                               PUT_LVALUE_NOKEEP, false);
                } else {
                    if (js_parse_assign_expr2(s, parse_flags))
                        goto var_error;
                    set_object_name(s, name);
                    /* mark source location for initializer */
                    emit_source_loc(s);
                    emit_op(s, (tok == TOK_CONST || tok == TOK_LET) ?
                        OP_scope_put_var_init : OP_scope_put_var);
                    emit_atom(s, name);
                    emit_u16(s, fd->scope_level);
                }
            } else {
                if (tok == TOK_CONST) {
                    js_parse_error(s, "missing initializer for const variable");
                    goto var_error;
                }
                if (tok == TOK_LET) {
                    /* initialize lexical variable upon entering its scope */
                    emit_source_loc(s);
                    emit_op(s, OP_undefined);
                    emit_op(s, OP_scope_put_var_init);
                    emit_atom(s, name);
                    emit_u16(s, fd->scope_level);
                } else if (tok == TOK_VAR) {
                    /* var declaration without initializer: emit OP_source_loc so
                       debugger/op-changed can map this declaration to source
                       even though no runtime bytecode would otherwise be
                       generated for a plain 'var v;'. */
                    emit_source_loc(s);
                    emit_op(s, OP_nop);
                }
            }
```