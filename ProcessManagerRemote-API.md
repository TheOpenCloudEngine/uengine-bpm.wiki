#ProcessManagerRemote API
ProcessManagerRemote는 프로세스에 관련된 전반적인 기능의 집합체인 인터페이스이다.

##초간단 프로세스 인스턴스 예제
```
    @Autowired
    @Qualifier("processManagerBeanForQueue")
    ProcessManagerRemote pm;  //@Service 로 ProcessService를 선언할 시에는 이 것이 재사용되어 문제가 발생한다.

    @Transactional
    public void runProcess(Map<String, String> paramMap) throws Exception{
//        this.run(paramMap);
//    }
//
//    public void run(Map<String, String> paramMap) throws Exception{
        //ProcessManagerRemote pm = MetaworksRemoteService.getComponent(ProcessManagerRemote.class);
        //tenant setting
        String defId = paramMap.get("defId");
        String userId = paramMap.get("userId");
        String userName = paramMap.get("userName");
        new TenantContext(paramMap.get("tenantId"));

        String initInstId = "";
        ProcessInstance instance = null;
        try {
            initInstId = pm.initializeProcess(defId);
            instance = pm.getProcessInstance(initInstId);
            if("1".equals(paramMap.get("isSim"))) {
                ((EJBProcessInstance)instance).getProcessInstanceDAO().set("isSim", Integer.valueOf(1));
                instance.setName("[Test] "+instance.getName());
            }

            RoleMapping roleMapping = RoleMapping.create();
            roleMapping.setName("Initiator");
            roleMapping.setEndpoint(userId);
            roleMapping.setResourceName(userName);
            roleMapping.fill(instance);
            instance.putRoleMapping(roleMapping);

            EJBProcessInstance ejbProcessInstance = (EJBProcessInstance)instance;
            ejbProcessInstance.getProcessInstanceDAO().set("initEP", "1");

            pm.putRoleMapping(initInstId, roleMapping);
            pm.setLoggedRoleMapping(roleMapping);
            pm.executeProcess(initInstId);
            pm.applyChanges();
        }catch (Exception e){
            e.printStackTrace();
        }
    }
}
```