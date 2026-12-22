# Gaming 模块规则

- 以父仓库 `AGENTS.md` 和 `docs/architecture/layering.md` 为准。
- interface、application、domain、infrastructure 的跨层入参与返回值使用接收/调用方自己的值对象；仅单个标量、ID 或枚举例外。
- application 统一编排跨模块调用；远程调用优先使用 Feign/API，调用目标模块 application 契约，不引用对方 domain。
- domain 只实现原子业务，不调用本模块 application/interface，也不跨模块直调 domain。
- 普通值对象使用普通类加 Lombok；record 仅用于外部配置。
- 所有 DTO、PO、VO、Command、Query、Result、Row、Record、Criteria 和领域模型统一放入各层 `model.<capability>` 子包。
- 单个值对象只承载一个业务能力，禁止聚合多个不同能力的领域实体、聚合根或无关输入。
- assembler 放在各层 `assembler` 子包，优先使用 MapStruct 隐式映射。
