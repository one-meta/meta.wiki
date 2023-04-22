> 本章节你将了解到
>
> 1.常见的问题
>
> 2.有用的开发技巧

## Q/A or Tips

1. 为什么批量删除要放在右下角？

   我猜是防呆操作

2. 如何调整编辑的样式（使用drawer）

   调整`<EditRowLayout>`

   ```react
             //在这里控制使用drawer还是modal，二选一
             setUpdateDrawerDetail={setUpdateDrawerDetail}
             // setUpdateModalDetail={setUpdateModalDetail}
   ```

3. 前端代码`index.tsx`中，很多功能都有注释，可以自己翻翻看

4. 前端提交数据时，如何做数据转换？（增加额外数据、删除部分字段、换行数据转数组...）

   查看`index.tsx`中的：POST 数据转换 *transformPostData*、GET 数据转换 *transformGetData*

   并在`<ProTableLayout>`中传入转换函数（取消对应注释即可）

5. 编辑时二次确认，`<ProTableLayout>`中*secondConfirm={true}*即可，可额外增加提示信息`secondConfirmContent={"是否继续"}`

6. 多选操作可以设置`index.tsx`的`<ProTableLayout>`中`showRowSelect={false}`进行取消

7. 单击行数据，增加背景色，双击取消，可设置`index.tsx`的`<ProTableLayout>`中`rowSelectBackground={true}`进行开启

8. 如果后端字段是两个单词（下划线隔开，如`app/ent/schema/user.go`中的`super_admin`），则需要添加`StructTag`，解决url中的参数带下划线时（两个单词带下划线）无法反序列化（无法查询）的问题

   ```go
   //增加 query的StructTag，解决url中的参数带下划线时（两个单词带下划线）无法反序列化,
   		field.Bool("super_admin").Default(false).Comment("超级管理员，可操作所有租户数据").StructTag(`query:"super_admin,omitempty"`),
   ```

9. 如果是从redis中反序列化，结构体需要添加 `redis:` tag

10. 实际开发中，如果修改了自动生成的文件，但不需要覆盖已有文件，则需要

    手动添加wire_set数据，包括：Service、Controller、api

    添加api对应的路由

    **如果覆盖已有文件，将丢失已修改代码**