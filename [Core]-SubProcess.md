# SubProcess.java 

서브프로세스는 프로세스 내의 어떤 구역을 정해서 구역 내의 액티비티들을 멀티플인스턴스로 여러번 실행할 수 있도록 해준다. 멀티플 인스턴스가 발생한 구역내에서의 변수값은 쪼개져서 내부의 영역에 전달 될 수 있다. 

![Example Multiple Instances Process](https://scontent-icn1-1.xx.fbcdn.net/t31.0-0/p480x480/14444618_10208006861474983_7586797608546107236_o.jpg)

## initiateSubProcess
## transferValues:  variable binding 값이 있다면, 각 executionScope 에 따른 변수 참조를 넣게 된다. 

```
protected void transferValues(ProcessInstance instance, ProcessInstance subProcessInstance, RoleMapping currentRoleMapping, Serializable currentVariableValue, int mappingIndex) throws Exception{
    //transfer the values of variables
    if(variableBindings !=null)
        for(int i=0; i<variableBindings.size(); i++){
            ParameterContext pvpc = variableBindings.get(i);
            if(pvpc.getVariable()==null || pvpc.getArgument()==null
                    || (pvpc.getDirection()!=null && pvpc.getDirection().equals(ParameterContext.DIRECTION_OUT))
                    )
                continue;

            boolean split = ((SubProcessParameterContext)pvpc).isSplit();

            Object val;
            if(getForEachVariable()!=null && getForEachVariable() == pvpc.getVariable()){
                split = true;
            }


            String currExecutionScope = instance.getExecutionScopeContext().getExecutionScope();
            instance.setExecutionScope(instance.getMainExecutionScope());

            ProcessVariableValue pvv = pvpc.getVariable().getMultiple(instance, "");

            instance.setExecutionScope(currExecutionScope);

            if(pvv==null)
                val=null;
            else{
                if((pvpc instanceof SubProcessParameterContext) && split){
                    if(pvv.size() <= mappingIndex){
                        mappingIndex = pvv.size() - 1; //move to the last element
                    }

                    VariablePointer vp = new VariablePointer();
                    vp.setKey(pvv.getName());
                    vp.setIndex(mappingIndex);
                    val = vp;

                }else{
                    VariablePointer vp = new VariablePointer();
                    vp.setKey(pvv.getName());
                    val = vp;
                }

            }

            instance.addDebugInfo("[SubProcessActivity] transferring main process' variable: ", pvpc.getVariable());
            instance.addDebugInfo(" to sub process' variable: ", pvpc.getArgument().getText());


            subProcessInstance.set("", pvpc.getVariable().getName(), (Serializable)val);
        }
```

## SubProcess 내에 HumanActivity 를 넣는 경우 동작

SubProcess 내에 HumanActivity 를 넣고, SubProcess 설정의 forEachVariable 을 배열 값을 가진 변수를 입력해주면, 다중값의 각 값들에 대하여 HumanActivity 를 실행하게 된다.

```
                      +------- Sub -------+
HumanActivity(1) ---> |  HumanActivity(2) |
                      +-------------------+

```

### HumanActivity(1) 설정
```
- parameters
-- variable:  var1
-- direction:  out
```

### SubProcess 설정
```
- forEachVariable:  var1
- variableBindings:
-- parameterContext
---- variable:  var1
---- split: true
```

### HumanActivity(2) 설정
```
- parameters
-- variable:  var1
-- direction:  in
```

### 변수선언
```
- var1:  String
```

## HumanActivity(1) 의 멀티플 값 입력 동작

![](https://scontent-icn1-1.xx.fbcdn.net/t31.0-8/14435147_10208006881755490_4354106239963251741_o.jpg)

## SubProcess 의 분배

SubProcess 의 분배에 의한 각 HumanActivity(2) 의 input 값의 배분 결과
![](https://scontent-icn1-1.xx.fbcdn.net/t31.0-8/14435394_10208006873475283_6008085934586950820_o.jpg)

그리고 그 중 하나의 HumanActivity(2) 를 선택했을때 해당 ExecutionScope 의 값만을 얻어온 결과
![](https://scontent-icn1-1.xx.fbcdn.net/t31.0-8/14444611_10208006875315329_620981791788451524_o.jpg)

### 위의 관련 DB table

bpm_worklist. execscope 에 SubActivity 내에 발생한 HumanActivity 들이 있다면, 워크아이템을 열거나 완료시에 어떤 ExecutionScope 에서 이들을 실행해야 할지를 저장해 놓는다. 

저장해 놓은 ExecutionScope 값을 기반으로 워크아이템을 열기 위하여 워크아이템 핸들러 UI 객체 (mw3 객체)에서는 executionScope 값을 property 값으로 갖는다):

```
WorkItemHandler.java :  setExecutionScope
```

해당 값은 WorkItem.java 의 detail 에서 값을 얻어온다.


### WorkItem.java

```
public void detail() throws Exception {

    IWorkItem workItem = databaseMe();

    Long instId = workItem.getInstId(); //since it knows metaworks IDAO will load all the field members from the table beyond the listed by setter/getter.
    String tracingTag = (String) workItem.get("trcTag"); //since it knows metaworks IDAO will load all the field members from the table beyond the listed by setter/getter.

    //WorkItemHandler workItemHandler;

    String tool = workItem.getTool();
    if (tool != null && tool.startsWith("mw3.")) {
        String metaworksHandler =
                tool.substring(4);

        workItemHandler = (WorkItemHandler) Thread.currentThread().getContextClassLoader().loadClass(metaworksHandler).newInstance();
    } else {
        if (workItemHandler != null && workItemHandler.getTaskId() != null) {
            workItemHandler = null;
        } else {
            workItemHandler = MetaworksRemoteService.getComponent(WorkItemHandler.class);
        }
    }

    if (workItemHandler != null) {
        workItemHandler.processManager = codiPmSVC;
        workItemHandler.setInstanceId(instId.toString());
        workItemHandler.setTaskId(getTaskId());
        workItemHandler.setTracingTag(tracingTag);
        workItemHandler.setRootInstId(this.getRootInstId());
        workItemHandler.setExecutionScope(workItem.getExecScope());

        workItemHandler.setMetaworksContext(new MetaworksContext());

        boolean editable = false;
        boolean existRoleMapping = false;

        if (DefaultWorkList.WORKITEM_STATUS_NEW.equals(getStatus()) ||
                DefaultWorkList.WORKITEM_STATUS_DRAFT.equals(getStatus()) ||
                DefaultWorkList.WORKITEM_STATUS_CONFIRMED.equals(getStatus())) {

            ProcessInstance instance = processManager.getProcessInstance(this.getInstId().toString());
            HumanActivity humanActivity = (HumanActivity) instance.getProcessDefinition().getActivity(tracingTag);


            RoleMapping roleMapping = humanActivity.getRole().getMapping(instance, tracingTag);

            if (roleMapping != null) {
                existRoleMapping = true;

                roleMapping.beforeFirst();

                do {
                    if (roleMapping.getEndpoint().equals(session.getEmployee().getEmpCode())) {
                        editable = true;

                        break;
                    }
                } while (roleMapping.next());
            }
        }

        if (editable) {
            if (this.getDispatchOption() == 1) {
                workItemHandler.getMetaworksContext().setWhen("compete");
            } else {
                workItemHandler.getMetaworksContext().setWhen(WHEN_EDIT);
            }

        } else if (!existRoleMapping && this.getDispatchOption() == 1) {
            workItemHandler.getMetaworksContext().setWhen("compete");
        } else {
            workItemHandler.getMetaworksContext().setWhen(WHEN_VIEW);
        }


        workItemHandler.session = session;

        workItemHandler.load();
    }
}
```


### WorkItemHandler.java:

ProcessVariableValue processVariableValue = pc.getVariable().getMultiple(instance, "”);

에서의 값이 여러값이면 안되고, 쪼개진 각자의 값이어야 한다. 

instance.variables hashtable 내의 값을 디버거로 찍어보면:

DefaultProcessInstance.java 의 getSourceValue 가 종국의 변수값을 얻어내는 기능:

```

public Serializable getSourceValue(String scopeByTracingTag, String key) throws Exception{

   ExecutionScopeContext originalScope = getExecutionScopeContext();;
   ExecutionScopeContext scope;

   Serializable value = null;

   do {
      scope = getExecutionScopeContext();

      String fullKey = createFullKey(scopeByTracingTag, key, false);

      if(variables.containsKey(fullKey)){
         value = (Serializable) variables.get(fullKey);

         break;
      }else {

         setExecutionScope(getMainExecutionScope());
      }

   }while(scope != null); //if value is not found in the scope, finding values to the parent scopes as well.

   setExecutionScopeContext(originalScope);

   return value;
}
```

createFullKey 에서 얻은 값이 executionScope 에 따라 variable ht key를 정확히 요청해야 한다. 
없다면, 상위의 값을 얻어온다. 즉, variable binding 을 해준적이 없다면, 해당 키에 값을 없을 것이므로, slipt 이 발생하지 않겠지…
처음 loop 의 fullKey는 ':1:var1' 이었다. 없다.. 없으면 상위 executionscope 의 값을 찾아본다. 

#### [!] 그러므로 메인의 값이 자꾸 넘어가는 경우라면, SubProcess 의 variable binding이 되었는지부터 확인해야 한다. 
#### [!] Sub 에 Sub 가 포함된 경우라면, main 으로만 거슬러 가는것이 유효한가? Sub 의 직상위 Main의 값을 찾아봐야 하는거 아닌가? —> 추후문제해결필요

## CallActivity 를 연결한 예제

기존 uEngine 3.x 와의 큰 차이점 중 하나는 SubProcess 와 CallActivity 의 구분이다. 기존에는 멀티플 인스턴스를 구성하기 위해서는 필수적으로 프로세스 정의를 쪼개어 나누어야만 했다. 즉, SubProcess와 CallActivity 는 하나였다. uEngine5 는 BPMN 2.0 을 지원하게 되면서 이 둘을 분리하여 하나의 프로세스 정의 내에 여러개의 멀티플 인스턴스 블록을 구성할 수 있게 되었다. 그로인해 오해려 불편해진 점도 있는데, CallActivity (uEngine 3.x 의 SubProcessActivity) 기능과 Multiple Instance 를 한번에 구성하고 싶다면 둘을 조합하여 구성해야 한다는 점이다. 아래의 예제는 이러한 구성을 보여준다.

```
                      +------ Sub -----+
                      |                |
HumanActivity(1) ---> |  CallActivity  |
                      |                |
                      +----------------+

```
아래 그림은 실행한 결과 시뮬레이션 화면이다
![](https://scontent-icn1-1.xx.fbcdn.net/v/t1.0-9/s851x315/14470449_10208006885275578_8384993588623172797_n.jpg?oh=5c63ddaf86f0cc2112d757f57053528d&oe=5873974C)


## Custom Activity 를 통한 멀티플 값의 생성과 각 분기의 값 전달 및 반영

앞서의 예제는 HumanActivity 를 통하여 멀티플 값을 입력 받고, 이를 HumanActivity 각자가 받아들여 반영할 수 있도록 된 예제이다. 이를 커스텀 액티비티를 통하여 값을 입력, 배분, 반영 하는 예제를 구현한 경우의 예제는 아래와 같다.
```
                                 +-------- Sub --------+
                                 |                     |
CreateMultipleValueActivity ---> |  DataInputActivity  |
                                 |                     |
                                 +---------------------+

- 변수선언:  
  var1: String

- CreateMultipleValueActivity(1) 의 선언
  outValue: var1

- DataInputActivity 의 선언
  outValue: var1

- Sub 의 선언
  HumanActivity 를 통한 예제와 동일한 설정

```
### CreateMultipleValueActivity.java
```

public class CreateMultipleValueActivity extends DefaultActivity {

    ProcessVariable outValue;
        public ProcessVariable getOutValue() {
            return outValue;
        }
        public void setOutValue(ProcessVariable outValue) {
            this.outValue = outValue;
        }

    @Override
    protected void executeActivity(final ProcessInstance instance) throws Exception {

        ProcessVariableValue pvv = new ProcessVariableValue();
        pvv.setValue("a");
        pvv.setValue("b");
        pvv.setValue("c");
        
        getOutValue().set(instance, "", pvv);

        super.executeActivity(instance);
    }

}

```

### DataInputActivity.java

```

public class DataInputActivity extends DefaultActivity {

    ProcessVariable outValue;
        public ProcessVariable getOutValue() {
            return outValue;
        }
        public void setOutValue(ProcessVariable outValue) {
            this.outValue = outValue;
        }

    @Override
    protected void executeActivity(final ProcessInstance instance) throws Exception {
       getOutValue().set(instance, "", "output of " + getInputValue());
        super.executeActivity(instance);
    }

}


```
이렇게 하면 멀티플로 발생한 각 브랜치의 변경값이 메인프로세스 변수값에도 반영되어, main 의 process 변수값은 아래와 같이 된다:

```
output of a
output of b
output of c
```













# Source .process file of this Example Process

```
<org.uengine.kernel.ProcessDefinition>
  <name>
    <text>Multiple Instance Example.process</text>
  </name>
  <cost>0</cost>
  <retryLimit>0</retryLimit>
  <retryDelay>60</retryDelay>
  <isHidden>false</isHidden>
  <integrity>0</integrity>
  <isDynamicChangeAllowed>true</isDynamicChangeAllowed>
  <isQueuingEnabled>false</isQueuingEnabled>
  <isFaultTolerant>false</isFaultTolerant>
  <childActivities>
    <org.uengine.kernel.HumanActivity>
      <parentActivity class="org.uengine.kernel.ProcessDefinition" reference="../../.."/>
      <name>
        <text>Human</text>
      </name>
      <description>
        <text></text>
      </description>
      <tracingTag>1</tracingTag>
      <cost>0</cost>
      <retryLimit>0</retryLimit>
      <retryDelay>60</retryDelay>
      <isHidden>false</isHidden>
      <integrity>1</integrity>
      <isDynamicChangeAllowed>true</isDynamicChangeAllowed>
      <isQueuingEnabled>false</isQueuingEnabled>
      <isFaultTolerant>false</isFaultTolerant>
      <elementView class="org.uengine.kernel.view.HumanActivityView">
        <id>OG_1941_2</id>
        <parent>OG_4754_28</parent>
        <shapeId>OG.shape.bpmn.A_HumanTask</shapeId>
        <x>181.0</x>
        <y>277.0</y>
        <width>100.0</width>
        <height>100.0</height>
        <toEdge>OG_1941_72</toEdge>
        <label>Human</label>
        <style>null</style>
        <index>9</index>
        <propertyDialogHeight>700</propertyDialogHeight>
        <propertyDialogWidth>800</propertyDialogWidth>
        <changed>true</changed>
        <byDrop>true</byDrop>
      </elementView>
      <document></document>
      <messageDefinition/>
      <parameters>
        <org.uengine.kernel.ParameterContext>
          <multipleInput>true</multipleInput>
          <argument>
            <text></text>
          </argument>
          <variable>
            <name>var1</name>
            <displayName>
              <text>var1</text>
            </displayName>
            <typeClassName>java.lang.String</typeClassName>
            <askWhenInit>false</askWhenInit>
            <isVolatile>false</isVolatile>
            <isDatabaseSynchronized>false</isDatabaseSynchronized>
          </variable>
          <direction>in-out</direction>
        </org.uengine.kernel.ParameterContext>
      </parameters>
      <mappingContexts/>
      <role>
        <name>role1</name>
        <dispatchingOption>0</dispatchingOption>
        <isHumanWorker>false</isHumanWorker>
        <askWhenInit>true</askWhenInit>
        <displayName>
          <text>role1</text>
        </displayName>
        <dontPersistResolutionResult>false</dontPersistResolutionResult>
      </role>
      <tool>defaultHandler</tool>
      <isSendEmailWorkitem>true</isSendEmailWorkitem>
      <isNotificationWorkitem>false</isNotificationWorkitem>
      <isAllowAnonymous>true</isAllowAnonymous>
      <duration>5</duration>
      <co2Emission>0</co2Emission>
      <workload>0</workload>
      <priority>0</priority>
      <instruction/>
      <keyword/>
    </org.uengine.kernel.HumanActivity>
    <org.uengine.kernel.bpmn.SubProcess>
      <parentActivity class="org.uengine.kernel.ProcessDefinition" reference="../../.."/>
      <name>
        <text>Sub</text>
      </name>
      <description>
        <text></text>
      </description>
      <tracingTag>2</tracingTag>
      <cost>0</cost>
      <retryLimit>0</retryLimit>
      <retryDelay>60</retryDelay>
      <isHidden>false</isHidden>
      <integrity>1</integrity>
      <isDynamicChangeAllowed>true</isDynamicChangeAllowed>
      <isQueuingEnabled>false</isQueuingEnabled>
      <isFaultTolerant>false</isFaultTolerant>
      <elementView class="org.uengine.kernel.bpmn.view.SubProcessView">
        <id>OG_1941_7</id>
        <parent>OG_4754_28</parent>
        <shapeId>OG.shape.bpmn.ScopeActivity</shapeId>
        <x>548.0</x>
        <y>274.0</y>
        <width>424.0</width>
        <height>252.0</height>
        <fromEdge>OG_1941_72</fromEdge>
        <label>Sub</label>
        <style>null</style>
        <index>10</index>
        <propertyDialogHeight>0</propertyDialogHeight>
        <propertyDialogWidth>0</propertyDialogWidth>
        <changed>true</changed>
        <byDrop>true</byDrop>
      </elementView>
      <document></document>
      <childActivities>
        <org.uengine.kernel.SubProcessActivity>
          <parentActivity class="org.uengine.kernel.bpmn.SubProcess" reference="../../.."/>
          <name>
            <text>Call</text>
          </name>
          <description>
            <text></text>
          </description>
          <tracingTag>3</tracingTag>
          <cost>0</cost>
          <retryLimit>0</retryLimit>
          <retryDelay>60</retryDelay>
          <isHidden>false</isHidden>
          <integrity>0</integrity>
          <isDynamicChangeAllowed>true</isDynamicChangeAllowed>
          <isQueuingEnabled>false</isQueuingEnabled>
          <isFaultTolerant>false</isFaultTolerant>
          <elementView class="org.uengine.kernel.view.SubProcessActivityView">
            <id>OG_1941_21</id>
            <parent>OG_1941_7</parent>
            <shapeId>OG.shape.bpmn.A_Task</shapeId>
            <x>640.0</x>
            <y>271.0</y>
            <width>100.0</width>
            <height>100.0</height>
            <fromEdge>OG_4754_221,OG_3808_77</fromEdge>
            <label>Call</label>
            <style>null</style>
            <index>5</index>
            <propertyDialogHeight>0</propertyDialogHeight>
            <propertyDialogWidth>0</propertyDialogWidth>
            <changed>true</changed>
            <byDrop>true</byDrop>
          </elementView>
          <document></document>
          <instanceId>&lt;%=Instance.Name%&gt;</instanceId>
          <definitionId>StarterPack/Scrum.method</definitionId>
          <versionSelectOption>0</versionSelectOption>
          <variableBindings class="org.uengine.kernel.SubProcessParameterContext-array">
            <org.uengine.kernel.SubProcessParameterContext>
              <multipleInput>false</multipleInput>
              <argument>
                <text>Requirements</text>
              </argument>
              <variable>
                <name>var1</name>
                <displayName/>
                <askWhenInit>false</askWhenInit>
                <defaultValue class="string"></defaultValue>
                <isVolatile>false</isVolatile>
                <isDatabaseSynchronized>false</isDatabaseSynchronized>
              </variable>
              <direction>in-out</direction>
              <split>true</split>
            </org.uengine.kernel.SubProcessParameterContext>
          </variableBindings>
          <runAndForget>false</runAndForget>
          <createAsRootProcess>false</createAsRootProcess>
          <multipleInstanceLabel/>
        </org.uengine.kernel.SubProcessActivity>
        <org.uengine.kernel.HumanActivity>
          <parentActivity class="org.uengine.kernel.bpmn.SubProcess" reference="../../.."/>
          <name>
            <text>Human</text>
          </name>
          <description>
            <text></text>
          </description>
          <tracingTag>4</tracingTag>
          <cost>0</cost>
          <retryLimit>0</retryLimit>
          <retryDelay>60</retryDelay>
          <isHidden>false</isHidden>
          <integrity>1</integrity>
          <isDynamicChangeAllowed>true</isDynamicChangeAllowed>
          <isQueuingEnabled>false</isQueuingEnabled>
          <isFaultTolerant>false</isFaultTolerant>
          <elementView class="org.uengine.kernel.view.HumanActivityView">
            <id>OG_4754_191</id>
            <parent>OG_1941_7</parent>
            <shapeId>OG.shape.bpmn.A_HumanTask</shapeId>
            <x>451.0</x>
            <y>273.0</y>
            <width>100.0</width>
            <height>100.0</height>
            <toEdge>OG_3808_77</toEdge>
            <label>Human</label>
            <style>null</style>
            <index>6</index>
            <propertyDialogHeight>700</propertyDialogHeight>
            <propertyDialogWidth>800</propertyDialogWidth>
            <changed>true</changed>
            <byDrop>true</byDrop>
          </elementView>
          <document></document>
          <messageDefinition/>
          <parameters>
            <org.uengine.kernel.ParameterContext>
              <multipleInput>false</multipleInput>
              <variable reference="../../../../../../org.uengine.kernel.HumanActivity/parameters/org.uengine.kernel.ParameterContext/variable"/>
              <direction>in-out</direction>
            </org.uengine.kernel.ParameterContext>
          </parameters>
          <mappingContexts/>
          <role>
            <name>role1</name>
            <dispatchingOption>0</dispatchingOption>
            <isHumanWorker>false</isHumanWorker>
            <askWhenInit>true</askWhenInit>
            <displayName>
              <text>role1</text>
            </displayName>
            <dontPersistResolutionResult>false</dontPersistResolutionResult>
          </role>
          <tool>defaultHandler</tool>
          <isSendEmailWorkitem>true</isSendEmailWorkitem>
          <isNotificationWorkitem>false</isNotificationWorkitem>
          <isAllowAnonymous>true</isAllowAnonymous>
          <duration>5</duration>
          <co2Emission>0</co2Emission>
          <workload>0</workload>
          <priority>0</priority>
          <instruction/>
          <keyword/>
        </org.uengine.kernel.HumanActivity>
      </childActivities>
      <pools/>
      <sequenceFlows>
        <org.uengine.kernel.bpmn.SequenceFlow>
          <relationView class="org.uengine.kernel.bpmn.view.SequenceFlowView">
            <TERMINAL__IN__OUT>_TERMINAL_C_INOUT_0</TERMINAL__IN__OUT>
            <id>OG_3808_77</id>
            <shapeId>OG.shape.EdgeShape</shapeId>
            <x>546.0</x>
            <y>272.0</y>
            <width>89.0</width>
            <height>0.0</height>
            <from>OG_4754_191_TERMINAL_C_INOUT_0</from>
            <to>OG_1941_21_TERMINAL_C_INOUT_0</to>
            <value>[501,272],[590,272]</value>
            <geom>%7Btype%3A%27PolyLine%27%2Cvertices%3A%5B%5B501%2C272%5D%2C%5B590%2C272%5D%5D%7D</geom>
            <style>%7B%22map%22%3A%7B%22stroke%22%3A%22black%22%2C%22fill-r%22%3A%22.5%22%2C%22fill-cx%22%3A%22.5%22%2C%22fill-cy%22%3A%22.5%22%2C%22fill%22%3A%22none%22%2C%22fill-opacity%22%3A0%2C%22label-position%22%3A%22center%22%2C%22stroke-width%22%3A1.5%2C%22stroke-opacity%22%3A1%2C%22edge-type%22%3A%22plain%22%2C%22edge-direction%22%3A%22c%20c%22%2C%22arrow-start%22%3A%22none%22%2C%22arrow-end%22%3A%22block%22%2C%22stroke-dasharray%22%3A%22%22%2C%22stroke-linejoin%22%3A%22round%22%2C%22cursor%22%3A%22pointer%22%2C%22map%22%3A%7B%22stroke%22%3A%22black%22%2C%22fill-r%22%3A%22.5%22%2C%22fill-cx%22%3A%22.5%22%2C%22fill-cy%22%3A%22.5%22%2C%22fill%22%3A%22none%22%2C%22fill-opacity%22%3A0%2C%22label-position%22%3A%22center%22%2C%22stroke-width%22%3A1.5%2C%22stroke-opacity%22%3A1%2C%22edge-type%22%3A%22plain%22%2C%22edge-direction%22%3A%22c%20c%22%2C%22arrow-start%22%3A%22none%22%2C%22arrow-end%22%3A%22block%22%2C%22stroke-dasharray%22%3A%22%22%2C%22stroke-linejoin%22%3A%22round%22%2C%22cursor%22%3A%22pointer%22%7D%7D%7D</style>
            <label></label>
            <needReconnect>false</needReconnect>
          </relationView>
          <sourceRef>4</sourceRef>
          <targetRef>3</targetRef>
        </org.uengine.kernel.bpmn.SequenceFlow>
      </sequenceFlows>
      <leaveEventListenersEvenIfOutOfScope>false</leaveEventListenersEvenIfOutOfScope>
      <isCollapsed>false</isCollapsed>
      <multipleInstanceOption>parallel</multipleInstanceOption>
      <instanceId>&lt;%=Instance.Name%&gt;</instanceId>
      <variableBindings>
        <org.uengine.kernel.SubProcessParameterContext>
          <multipleInput>false</multipleInput>
          <variable>
            <name>var1</name>
            <displayName/>
            <askWhenInit>false</askWhenInit>
            <defaultValue class="string"></defaultValue>
            <isVolatile>false</isVolatile>
            <isDatabaseSynchronized>false</isDatabaseSynchronized>
          </variable>
          <direction>in-out</direction>
          <split>true</split>
        </org.uengine.kernel.SubProcessParameterContext>
      </variableBindings>
      <runAndForget>false</runAndForget>
      <createAsRootProcess>false</createAsRootProcess>
      <multipleInstanceLabel/>
      <forEachVariable>
        <name>var1</name>
        <displayName/>
        <askWhenInit>false</askWhenInit>
        <defaultValue class="string"></defaultValue>
        <isVolatile>false</isVolatile>
        <isDatabaseSynchronized>false</isDatabaseSynchronized>
      </forEachVariable>
    </org.uengine.kernel.bpmn.SubProcess>
  </childActivities>
  <pools/>
  <roles>
    <org.uengine.kernel.Role>
      <name>role1</name>
      <dispatchingOption>0</dispatchingOption>
      <isHumanWorker>false</isHumanWorker>
      <askWhenInit>true</askWhenInit>
      <displayName>
        <text>role1</text>
      </displayName>
      <dontPersistResolutionResult>false</dontPersistResolutionResult>
      <elementView class="org.uengine.kernel.view.RoleView">
        <id>OG_4754_28</id>
        <parent>null</parent>
        <shapeId>OG.shape.HorizontalLaneShape</shapeId>
        <x>451.0</x>
        <y>268.0</y>
        <width>762.0</width>
        <height>424.0</height>
        <label>role1</label>
        <style>null</style>
        <index>0</index>
        <propertyDialogHeight>0</propertyDialogHeight>
        <propertyDialogWidth>0</propertyDialogWidth>
        <changed>true</changed>
        <byDrop>true</byDrop>
      </elementView>
    </org.uengine.kernel.Role>
  </roles>
  <sequenceFlows>
    <org.uengine.kernel.bpmn.SequenceFlow>
      <relationView class="org.uengine.kernel.bpmn.view.SequenceFlowView">
        <TERMINAL__IN__OUT>_TERMINAL_C_INOUT_0</TERMINAL__IN__OUT>
        <id>OG_1941_72</id>
        <shapeId>OG.shape.EdgeShape</shapeId>
        <x>284.0</x>
        <y>276.0</y>
        <width>105.0</width>
        <height>0.0</height>
        <from>OG_1941_2_TERMINAL_C_INOUT_0</from>
        <to>OG_1941_7_TERMINAL_C_INOUT_0</to>
        <value>[231,276],[336,276]</value>
        <geom>%7Btype%3A%27PolyLine%27%2Cvertices%3A%5B%5B231%2C276%5D%2C%5B336%2C276%5D%5D%7D</geom>
        <style>%7B%22map%22%3A%7B%22stroke%22%3A%22black%22%2C%22fill-r%22%3A%22.5%22%2C%22fill-cx%22%3A%22.5%22%2C%22fill-cy%22%3A%22.5%22%2C%22fill%22%3A%22none%22%2C%22fill-opacity%22%3A0%2C%22label-position%22%3A%22center%22%2C%22stroke-width%22%3A1.5%2C%22stroke-opacity%22%3A1%2C%22edge-type%22%3A%22plain%22%2C%22edge-direction%22%3A%22c%20c%22%2C%22arrow-start%22%3A%22none%22%2C%22arrow-end%22%3A%22block%22%2C%22stroke-dasharray%22%3A%22%22%2C%22stroke-linejoin%22%3A%22round%22%2C%22cursor%22%3A%22pointer%22%2C%22map%22%3A%7B%22stroke%22%3A%22black%22%2C%22fill-r%22%3A%22.5%22%2C%22fill-cx%22%3A%22.5%22%2C%22fill-cy%22%3A%22.5%22%2C%22fill%22%3A%22none%22%2C%22fill-opacity%22%3A0%2C%22label-position%22%3A%22center%22%2C%22stroke-width%22%3A1.5%2C%22stroke-opacity%22%3A1%2C%22edge-type%22%3A%22plain%22%2C%22edge-direction%22%3A%22c%20c%22%2C%22arrow-start%22%3A%22none%22%2C%22arrow-end%22%3A%22block%22%2C%22stroke-dasharray%22%3A%22%22%2C%22stroke-linejoin%22%3A%22round%22%2C%22cursor%22%3A%22pointer%22%2C%22map%22%3A%7B%22stroke%22%3A%22black%22%2C%22fill-r%22%3A%22.5%22%2C%22fill-cx%22%3A%22.5%22%2C%22fill-cy%22%3A%22.5%22%2C%22fill%22%3A%22none%22%2C%22fill-opacity%22%3A0%2C%22label-position%22%3A%22center%22%2C%22stroke-width%22%3A1.5%2C%22stroke-opacity%22%3A1%2C%22edge-type%22%3A%22plain%22%2C%22edge-direction%22%3A%22c%20c%22%2C%22arrow-start%22%3A%22none%22%2C%22arrow-end%22%3A%22block%22%2C%22stroke-dasharray%22%3A%22%22%2C%22stroke-linejoin%22%3A%22round%22%2C%22cursor%22%3A%22pointer%22%2C%22map%22%3A%7B%22stroke%22%3A%22black%22%2C%22fill-r%22%3A%22.5%22%2C%22fill-cx%22%3A%22.5%22%2C%22fill-cy%22%3A%22.5%22%2C%22fill%22%3A%22none%22%2C%22fill-opacity%22%3A0%2C%22label-position%22%3A%22center%22%2C%22stroke-width%22%3A1.5%2C%22stroke-opacity%22%3A1%2C%22edge-type%22%3A%22plain%22%2C%22edge-direction%22%3A%22c%20c%22%2C%22arrow-start%22%3A%22none%22%2C%22arrow-end%22%3A%22block%22%2C%22stroke-dasharray%22%3A%22%22%2C%22stroke-linejoin%22%3A%22round%22%2C%22cursor%22%3A%22pointer%22%7D%7D%7D%7D%7D</style>
        <label></label>
        <needReconnect>false</needReconnect>
      </relationView>
      <sourceRef>1</sourceRef>
      <targetRef>2</targetRef>
    </org.uengine.kernel.bpmn.SequenceFlow>
  </sequenceFlows>
  <processVariableDescriptors>
    <org.uengine.kernel.ProcessVariable reference="../../childActivities/org.uengine.kernel.HumanActivity/parameters/org.uengine.kernel.ParameterContext/variable"/>
  </processVariableDescriptors>
  <leaveEventListenersEvenIfOutOfScope>false</leaveEventListenersEvenIfOutOfScope>
  <isCollapsed>false</isCollapsed>
  <thumbnailURL>data:image/svg+xml;utf-8,&lt;svg height=&quot;720&quot; version=&quot;1.1&quot; width=&quot;1320&quot; xmlns=&quot;http://www.w3.org/2000/svg&quot; xmlns:xlink=&quot;http://www.w3.org/1999/xlink&quot; style=&quot;overflow: hidden; position: relative; left: -0.111115px; top: -0.663208px; -webkit-user-select: none; background-color: rgb(249, 249, 249);&quot; id=&quot;OG_2090&quot;&gt;&lt;desc style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;&gt;Created with Raphaël 2.1.0&lt;/desc&gt;&lt;defs style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;&gt;&lt;radialGradient id=&quot;187r_.1__.1__FFFFFF-_FFFFCC&quot; fx=&quot;.1&quot; fy=&quot;.1&quot; r=&quot;1&quot; cx=&quot;0.1&quot; cy=&quot;0.1&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;&gt;&lt;stop offset=&quot;0%&quot; stop-color=&quot;#ffffff&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;/&gt;&lt;stop offset=&quot;100%&quot; stop-color=&quot;#ffffcc&quot; stop-opacity=&quot;1&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;/&gt;&lt;/radialGradient&gt;&lt;radialGradient id=&quot;202r_.1__.1__FFFFFF-_FFFFCC&quot; fx=&quot;.1&quot; fy=&quot;.1&quot; r=&quot;1&quot; cx=&quot;0.1&quot; cy=&quot;0.1&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;&gt;&lt;stop offset=&quot;0%&quot; stop-color=&quot;#ffffff&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;/&gt;&lt;stop offset=&quot;100%&quot; stop-color=&quot;#ffffcc&quot; stop-opacity=&quot;1&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;/&gt;&lt;/radialGradient&gt;&lt;radialGradient id=&quot;209r_.1__.1__FFFFFF-_FFFFCC&quot; fx=&quot;.1&quot; fy=&quot;.1&quot; r=&quot;1&quot; cx=&quot;0.1&quot; cy=&quot;0.1&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;&gt;&lt;stop offset=&quot;0%&quot; stop-color=&quot;#ffffff&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;/&gt;&lt;stop offset=&quot;100%&quot; stop-color=&quot;#ffffcc&quot; stop-opacity=&quot;1&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;/&gt;&lt;/radialGradient&gt;&lt;path stroke-linecap=&quot;round&quot; d=&quot;M5,0 0,2.5 5,5z&quot; id=&quot;raphael-marker-block&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;/&gt;&lt;marker id=&quot;raphael-marker-endblock77OG_2090&quot; markerHeight=&quot;7&quot; markerWidth=&quot;7&quot; orient=&quot;auto&quot; refX=&quot;3.5&quot; refY=&quot;3.5&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;&gt;&lt;use xmlns:xlink=&quot;http://www.w3.org/1999/xlink&quot; xlink:href=&quot;#raphael-marker-block&quot; transform=&quot;rotate(180 3.5 3.5) scale(1.4,1.4)&quot; stroke-width=&quot;0.7143&quot; fill=&quot;black&quot; fill-opacity=&quot;1&quot; stroke=&quot;none&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;/&gt;&lt;/marker&gt;&lt;/defs&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_2090_0&quot; _type=&quot;ROOT&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot; transform=&quot;scale(1)&quot;&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_4754_28&quot; _type=&quot;SHAPE&quot; _shape=&quot;GROUP&quot; _shape_id=&quot;OG.shape.HorizontalLaneShape&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); cursor: move; position: relative;&quot;&gt;&lt;path fill=&quot;#ffffff&quot; stroke=&quot;#000000&quot; d=&quot;M70,56L832,56L832,480L70,480L70,56&quot; fill-r=&quot;.5&quot; fill-cx=&quot;.5&quot; fill-cy=&quot;.5&quot; fill-opacity=&quot;0&quot; id=&quot;OG_2090_18&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M70,56L832,56L832,480L70,480L70,56&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_19&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M70,56L832,56L832,480L70,480L70,56&quot; fill-r=&quot;.5&quot; fill-cx=&quot;.5&quot; fill-cy=&quot;.5&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;15&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_20&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M70,56L832,56L832,480L70,480L70,56&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_21&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;path fill=&quot;#ffffff&quot; stroke=&quot;#000000&quot; d=&quot;M90,56L90,480&quot; fill-r=&quot;.5&quot; fill-cx=&quot;.5&quot; fill-cy=&quot;.5&quot; fill-opacity=&quot;0&quot; id=&quot;OG_2090_22&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M90,56L90,480&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_23&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;path fill=&quot;#ffffff&quot; stroke=&quot;#000000&quot; d=&quot;M70,56L90,56L90,480L70,480L70,56&quot; fill-r=&quot;.5&quot; fill-cx=&quot;.5&quot; fill-cy=&quot;.5&quot; fill-opacity=&quot;0&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_24&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0; cursor: move;&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M70,56L90,56L90,480L70,480L70,56&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_25&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_4754_28_LABEL&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;&gt;&lt;foreignObject x=&quot;67&quot; y=&quot;261&quot; width=&quot;27&quot; height=&quot;14&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); font-size: 12px; cursor: move; text-anchor: middle; background-color: rgb(255, 255, 255);&quot; stroke=&quot;none&quot; fill=&quot;#000000&quot; font-size=&quot;12px&quot; fill-opacity=&quot;1&quot; transform=&quot;matrix(0,-1,1,0,-187.5,348.5)&quot; text-anchor=&quot;middle&quot; id=&quot;OG_4754_28_LABELFO&quot;&gt;&lt;tspan xmlns=&quot;http://www.w3.org/1999/xhtml&quot;&gt;role1&lt;/tspan&gt;&lt;/foreignObject&gt;&lt;/g&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_1941_2&quot; _type=&quot;SHAPE&quot; _shape=&quot;GROUP&quot; _shape_id=&quot;OG.shape.bpmn.A_HumanTask&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); cursor: move; position: relative;&quot; _toedge=&quot;OG_1941_72&quot;&gt;&lt;path fill=&quot;url(#187r_.1__.1__FFFFFF-_FFFFCC)&quot; stroke=&quot;#000000&quot; d=&quot;M131,237Q131,227,141,227L221,227Q231,227,231,237L231,317Q231,327,221,327L141,327Q131,327,131,317Z&quot; fill-r=&quot;1&quot; fill-cx=&quot;0.1&quot; fill-cy=&quot;0.1&quot; opacity=&quot;1&quot; fill-opacity=&quot;1&quot; stroke-width=&quot;1.2&quot; r=&quot;10&quot; id=&quot;OG_2090_2&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); opacity: 1; fill-opacity: 1;&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M131,237Q131,227,141,227L221,227Q231,227,231,237L231,317Q231,327,221,327L141,327Q131,327,131,317Z&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_3&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M131,227L231,227L231,327L131,327L131,227&quot; fill-r=&quot;.5&quot; fill-cx=&quot;.5&quot; fill-cy=&quot;.5&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;15&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_4&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M131,227L231,227L231,327L131,327L131,227&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_5&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;image x=&quot;136&quot; y=&quot;232&quot; width=&quot;20&quot; height=&quot;20&quot; preserveAspectRatio=&quot;none&quot; title=&quot;undefined&quot; xmlns:xlink=&quot;http://www.w3.org/1999/xlink&quot; xlink:href=&quot;resources/images/symbol/User.png&quot; id=&quot;OG_1941_2_TASKTYPE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;/&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_1941_2_LABEL&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;&gt;&lt;foreignObject x=&quot;162&quot; y=&quot;270&quot; width=&quot;39&quot; height=&quot;14&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); font-size: 12px; cursor: move; text-anchor: middle; background-color: rgb(255, 255, 255);&quot; stroke=&quot;none&quot; fill=&quot;#000000&quot; font-size=&quot;12px&quot; fill-opacity=&quot;1&quot; text-anchor=&quot;middle&quot; id=&quot;OG_1941_2_LABELFO&quot;&gt;&lt;tspan xmlns=&quot;http://www.w3.org/1999/xhtml&quot;&gt;Human&lt;/tspan&gt;&lt;/foreignObject&gt;&lt;/g&gt;&lt;/g&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_1941_7&quot; _type=&quot;SHAPE&quot; _shape=&quot;GROUP&quot; _shape_id=&quot;OG.shape.bpmn.ScopeActivity&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); cursor: move; position: relative;&quot; _fromedge=&quot;OG_1941_72&quot;&gt;&lt;path fill=&quot;#ffffff&quot; stroke=&quot;#000000&quot; d=&quot;M336,154Q336,148,342,148L754,148Q760,148,760,154L760,394Q760,400,754,400L342,400Q336,400,336,394Z&quot; fill-r=&quot;.5&quot; fill-cx=&quot;.5&quot; fill-cy=&quot;.5&quot; fill-opacity=&quot;0&quot; r=&quot;6&quot; text-anchor=&quot;start&quot; id=&quot;OG_2090_6&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); text-anchor: start;&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M336,154Q336,148,342,148L754,148Q760,148,760,154L760,394Q760,400,754,400L342,400Q336,400,336,394Z&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_7&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M336,148L760,148L760,400L336,400L336,148&quot; fill-r=&quot;.5&quot; fill-cx=&quot;.5&quot; fill-cy=&quot;.5&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;15&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_8&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M336,148L760,148L760,400L336,400L336,148&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_9&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_1941_7_LABEL&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;&gt;&lt;foreignObject x=&quot;341&quot; y=&quot;153&quot; width=&quot;22&quot; height=&quot;14&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); font-size: 12px; cursor: move; text-anchor: start; background-color: rgb(255, 255, 255);&quot; stroke=&quot;none&quot; fill=&quot;#000000&quot; font-size=&quot;12px&quot; fill-opacity=&quot;1&quot; text-anchor=&quot;start&quot; id=&quot;OG_1941_7_LABELFO&quot;&gt;&lt;tspan xmlns=&quot;http://www.w3.org/1999/xhtml&quot;&gt;Sub&lt;/tspan&gt;&lt;/foreignObject&gt;&lt;/g&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_1941_21&quot; _type=&quot;SHAPE&quot; _shape=&quot;GROUP&quot; _shape_id=&quot;OG.shape.bpmn.A_Task&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); cursor: move; position: relative;&quot; _fromedge=&quot;OG_4754_221,OG_3808_77&quot; droppable=&quot;true&quot;&gt;&lt;path fill=&quot;url(#202r_.1__.1__FFFFFF-_FFFFCC)&quot; stroke=&quot;#000000&quot; d=&quot;M590,231Q590,221,600,221L680,221Q690,221,690,231L690,311Q690,321,680,321L600,321Q590,321,590,311Z&quot; fill-r=&quot;1&quot; fill-cx=&quot;0.1&quot; fill-cy=&quot;0.1&quot; opacity=&quot;1&quot; fill-opacity=&quot;1&quot; stroke-width=&quot;1.2&quot; r=&quot;10&quot; id=&quot;OG_2090_10&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); opacity: 1; fill-opacity: 1;&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M590,231Q590,221,600,221L680,221Q690,221,690,231L690,311Q690,321,680,321L600,321Q590,321,590,311Z&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_11&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M590,221L690,221L690,321L590,321L590,221&quot; fill-r=&quot;.5&quot; fill-cx=&quot;.5&quot; fill-cy=&quot;.5&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;15&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_12&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M590,221L690,221L690,321L590,321L590,221&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_13&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_1941_21_LABEL&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;&gt;&lt;foreignObject x=&quot;630&quot; y=&quot;264&quot; width=&quot;21&quot; height=&quot;14&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); font-size: 12px; cursor: move; text-anchor: middle; background-color: rgb(255, 255, 255);&quot; stroke=&quot;none&quot; fill=&quot;#000000&quot; font-size=&quot;12px&quot; fill-opacity=&quot;1&quot; text-anchor=&quot;middle&quot; id=&quot;OG_1941_21_LABELFO&quot;&gt;&lt;tspan xmlns=&quot;http://www.w3.org/1999/xhtml&quot;&gt;Call&lt;/tspan&gt;&lt;/foreignObject&gt;&lt;/g&gt;&lt;/g&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_4754_191&quot; _type=&quot;SHAPE&quot; _shape=&quot;GROUP&quot; _shape_id=&quot;OG.shape.bpmn.A_HumanTask&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); cursor: move; position: relative;&quot; _toedge=&quot;OG_3808_77&quot;&gt;&lt;path fill=&quot;url(#209r_.1__.1__FFFFFF-_FFFFCC)&quot; stroke=&quot;#000000&quot; d=&quot;M401,233Q401,223,411,223L491,223Q501,223,501,233L501,313Q501,323,491,323L411,323Q401,323,401,313Z&quot; fill-r=&quot;1&quot; fill-cx=&quot;0.1&quot; fill-cy=&quot;0.1&quot; opacity=&quot;1&quot; fill-opacity=&quot;1&quot; stroke-width=&quot;1.2&quot; r=&quot;10&quot; id=&quot;OG_2090_14&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); opacity: 1; fill-opacity: 1;&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M401,233Q401,223,411,223L491,223Q501,223,501,233L501,313Q501,323,491,323L411,323Q401,323,401,313Z&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_15&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M401,223L501,223L501,323L401,323L401,223&quot; fill-r=&quot;.5&quot; fill-cx=&quot;.5&quot; fill-cy=&quot;.5&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;15&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_16&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M401,223L501,223L501,323L401,323L401,223&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_17&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;image x=&quot;406&quot; y=&quot;228&quot; width=&quot;20&quot; height=&quot;20&quot; preserveAspectRatio=&quot;none&quot; title=&quot;undefined&quot; xmlns:xlink=&quot;http://www.w3.org/1999/xlink&quot; xlink:href=&quot;resources/images/symbol/User.png&quot; id=&quot;OG_4754_191_TASKTYPE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;/&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_4754_191_LABEL&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;&gt;&lt;foreignObject x=&quot;432&quot; y=&quot;266&quot; width=&quot;39&quot; height=&quot;14&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); font-size: 12px; cursor: move; text-anchor: middle; background-color: rgb(255, 255, 255);&quot; stroke=&quot;none&quot; fill=&quot;#000000&quot; font-size=&quot;12px&quot; fill-opacity=&quot;1&quot; text-anchor=&quot;middle&quot; id=&quot;OG_4754_191_LABELFO&quot;&gt;&lt;tspan xmlns=&quot;http://www.w3.org/1999/xhtml&quot;&gt;Human&lt;/tspan&gt;&lt;/foreignObject&gt;&lt;/g&gt;&lt;/g&gt;&lt;/g&gt;&lt;/g&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_3808_77&quot; _type=&quot;SHAPE&quot; _shape=&quot;EDGE&quot; _shape_id=&quot;OG.shape.EdgeShape&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); cursor: pointer;&quot; _from=&quot;OG_4754_191_TERMINAL_C_INOUT_0&quot; _to=&quot;OG_1941_21_TERMINAL_C_INOUT_0&quot;&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#000000&quot; d=&quot;M501,272C501,272,565.6501904129982,272,584.7485132644942,272&quot; fill-r=&quot;.5&quot; fill-cx=&quot;.5&quot; fill-cy=&quot;.5&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;1.5&quot; stroke-opacity=&quot;1&quot; marker-end=&quot;url(#raphael-marker-endblock77OG_2090)&quot; stroke-dasharray=&quot;0&quot; stroke-linejoin=&quot;round&quot; id=&quot;OG_2090_38&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 1; stroke-linejoin: round; cursor: pointer;&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M501,272L590,272&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_39&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_3808_77_LABEL&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;&gt;&lt;foreignObject x=&quot;503&quot; y=&quot;272&quot; width=&quot;89&quot; height=&quot;0&quot; stroke=&quot;none&quot; fill=&quot;#000000&quot; font-size=&quot;12px&quot; fill-opacity=&quot;1&quot; text-anchor=&quot;middle&quot; id=&quot;OG_3808_77_LABELFO&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); font-size: 12px; cursor: move; text-anchor: middle;&quot;/&gt;&lt;/g&gt;&lt;/g&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_1941_72&quot; _type=&quot;SHAPE&quot; _shape=&quot;EDGE&quot; _shape_id=&quot;OG.shape.EdgeShape&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); cursor: pointer;&quot; _from=&quot;OG_1941_2_TERMINAL_C_INOUT_0&quot; _to=&quot;OG_1941_7_TERMINAL_C_INOUT_0&quot;&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#000000&quot; d=&quot;M231,276C231,276,309.5175096988678,276,330.75710949045606,276&quot; fill-r=&quot;.5&quot; fill-cx=&quot;.5&quot; fill-cy=&quot;.5&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;1.5&quot; stroke-opacity=&quot;1&quot; marker-end=&quot;url(#raphael-marker-endblock77OG_2090)&quot; stroke-dasharray=&quot;0&quot; stroke-linejoin=&quot;round&quot; id=&quot;OG_2090_52&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 1; stroke-linejoin: round; cursor: pointer;&quot;/&gt;&lt;path fill=&quot;none&quot; stroke=&quot;#ffffff&quot; d=&quot;M231,276L336,276&quot; fill-opacity=&quot;0&quot; stroke-width=&quot;20&quot; stroke-opacity=&quot;0&quot; id=&quot;OG_2090_53&quot; name=&quot;CONNECT_GUIDE&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); stroke-opacity: 0;&quot;/&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_1941_72_LABEL&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot;&gt;&lt;foreignObject x=&quot;233&quot; y=&quot;276&quot; width=&quot;105&quot; height=&quot;0&quot; stroke=&quot;none&quot; fill=&quot;#000000&quot; font-size=&quot;12px&quot; fill-opacity=&quot;1&quot; text-anchor=&quot;middle&quot; id=&quot;OG_1941_72_LABELFO&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0); font-size: 12px; cursor: move; text-anchor: middle;&quot;/&gt;&lt;/g&gt;&lt;/g&gt;&lt;/g&gt;&lt;g x=&quot;0&quot; y=&quot;0&quot; fill=&quot;none&quot; stroke=&quot;#000&quot; id=&quot;OG_2090_1&quot; _type=&quot;ETC&quot; style=&quot;-webkit-tap-highlight-color: rgba(0, 0, 0, 0);&quot; transform=&quot;scale(1)&quot;/&gt;&lt;/svg&gt;</thumbnailURL>
  <serviceDefinitions/>
  <defaultFlowchartViewType>swimlane</defaultFlowchartViewType>
  <defaultFlowchartViewOption>vertical</defaultFlowchartViewOption>
  <isAbstract>false</isAbstract>
  <duration>10</duration>
  <simulationInstanceCount>10</simulationInstanceCount>
  <simulationInputFrequency>10</simulationInputFrequency>
  <simulationInputFrequencyDeviation>0</simulationInputFrequencyDeviation>
  <archive>true</archive>
  <uEngineVersion>0</uEngineVersion>
  <version>0</version>
  <isAdhoc>true</isAdhoc>
  <initiateByFirstWorkitem>true</initiateByFirstWorkitem>
  <isVolatile>false</isVolatile>
  <activitySequence>4</activitySequence>
</org.uengine.kernel.ProcessDefinition>
```
