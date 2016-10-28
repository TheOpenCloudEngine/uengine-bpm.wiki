#ProcessManagerRemote API
ProcessManagerRemote는 프로세스에 관련된 전반적인 기능의 집합체인 인터페이스이다.

##초간단 프로세스 인스턴스 예제
```
    @Autowired
    @Qualifier("processManagerBeanForQueue")
    ProcessManagerRemote pm;  //@Service 로 ProcessService를 선언할 시에는 이 것이 재사용되어 문제가 발생한다.

    @Transactional
    public void runProcess(Map<String, String> paramMap) throws Exception{
        String defId = paramMap.get("defId");
        String userId = paramMap.get("userId");
        String userName = paramMap.get("userName");
        String processVariableValue = paramMap.get("pvv");
        new TenantContext(paramMap.get("tenantId"));

        String initInstId = "";
        ProcessInstance instance = null;
        try {
            
            // initializeProcess를 통해서 인스턴스 아이디를 생성한다.
            initInstId = pm.initializeProcess(defId);

            // 생성된 아이디를 통해서 instance객체를 만든다.
            instance = pm.getProcessInstance(initInstId);
            if("1".equals(paramMap.get("isSim"))) {
                // EJBProcessInstance로 캐스팅을 하면 BPM_PROCINST테이블의 컬럼에 접근할 수 있다.
                // 이 로직은 리퀘스트에 담겨있는 시뮬레이션 여부를 담고 있는 isSim을 통해서
                // BPM_PROCINST테이블의 isSim컬럼에 해당 값을 세팅하게 된다.
                ((EJBProcessInstance)instance).getProcessInstanceDAO().set("isSim", Integer.valueOf(1));

                // 인스턴스명을 설정한다.
                instance.setName("[Test] "+instance.getName());
            }
            
            // instance ProcessVariable Setting
            // spece uses Method : instance.set("프로세스 변수명", value);
            instance.set("프로세스 변수명1", processVariableValue1);
            instance.set("프로세스 변수명2", processVariableValue2);
            // 스펙을 호출하면서 관련 변수값들을 세팅한다.

            // 롤매핑 설정
            RoleMapping roleMapping = RoleMapping.create();
            roleMapping.setName("Initiator");
            roleMapping.setEndpoint(userId);
            roleMapping.setResourceName(userName);
            roleMapping.fill(instance);
            instance.putRoleMapping(roleMapping);

            EJBProcessInstance ejbProcessInstance = (EJBProcessInstance)instance;
            ejbProcessInstance.getProcessInstanceDAO().set("initEP", "1");

            // pm객체에 위에 생성한 롤매핑을 인스턴스에 세팅한다.
            pm.putRoleMapping(initInstId, roleMapping);
            pm.setLoggedRoleMapping(roleMapping);
 
            // 실제로 프로세스를 실행한다.
            // 이때 실제 DB에 해당 값이 들어간다.            
            pm.executeProcess(initInstId);

            // transaction
            pm.applyChanges();
        }catch (Exception e){
            e.printStackTrace();
        }
    }
```

## Spec Description

###public String initializeProcess(String defVerId) throws RemoteException;
```
용도      : procss를 초기화 한다.
파라미터  : defVerId - definition version의 ID값
반환값    : instance의 ID값
```

###public ProcessInstance getProcessInstance(String instanceId) throws RemoteException;
```
용도 해당  : instanceId의 processInstace 객체를 얻어온다.
파라미터   : instanceId – processInstance의 ID값
반환값     : ProcessInstance 객체를 반환한다.
```

###public void executeProcess(String instanceId) throws RemoteException;
```
용도 해당 : instanceid의 procssInstance를 실행 개시한다.
파라미터  : instanceId - instance의 ID값
반환값    : 없음(void)
```

## FAQ

### Production Version 으로 프로세스 정의 시작시키기

```
	@Autowired
	VersionManager versionManager;

...
	versionManager.setAppName("codi");
	String prodDefId = versionManager.getProductionResourcePath(defId);

	processManager.initializeProcess(prodDefId);
```