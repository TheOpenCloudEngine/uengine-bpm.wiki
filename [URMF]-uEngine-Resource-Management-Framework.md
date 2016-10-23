# Introduction

uEngine Resource Management framework (URMF) is intended for separating diverse physical storage mechanisms like file system or object storages from your abstracted resource object models. It is employed in uEngine BPM's process definition resource navigator and Essencia's subject resource navigator. URMF can be used alone and work together with Metaworks3 and UMF (uEnigne Modeling Framework). With UMF and mw3, Resources can be autonomously opened and stored with it's corresponding Modelers by referencing it's file extension name.

# Members
```
ResourceManager
Storage
  +-  LocalFileStorage
  +-  AmazonS3Storage
IResource
  +-  IContainer
  +-  DefaultResource
      +-  ContainerResource
```

## ResourceManager
ResourceManager has overall interfaces for manipulating the IResource object - storing, loading, deleting, moving, copying, and getting input or output stream for Resources. As you can see with following source code, the ResourceManager delegates all the requests to the it's physical Storage, and the Storage can be diverse since it is an interface.

```
package org.uengine.modeling.resource;

public class ResourceManager implements Storage{

    @Override
    public void delete(IResource resource) throws IOException {
        getStorage().delete(resource);
    }

    @Override
    public void rename(IResource resource, String newName) {
        getStorage().rename(resource, newName);
    }

    @Override
    public void copy(IResource src, String desPath) throws Exception {
        getStorage().copy(src, desPath);
    }

    @Override
    public void move(IResource src, IContainer container) throws IOException {
        getStorage().move(src, container);
    }

    @Override
    public List<IResource> listFiles(IContainer containerResource) throws Exception {
        return getStorage().listFiles(containerResource);
    }

    @Override
    public void createFolder(IContainer containerResource) throws Exception {
        getStorage().createFolder(containerResource);
    }

    @Override
    public boolean exists(IResource resource) throws Exception {
        return getStorage().exists(resource);
    }

    @Override
    public Object getObject(IResource resource) throws Exception {
        TransactionContext.getThreadLocalInstance().setSharedContext("resourceManager.resourcePath", resource.getPath());

        Object object = getStorage().getObject(resource);

        if(object instanceof List && object != null){
            try{
                ((List) object).iterator();
            }catch (java.util.ConcurrentModificationException cme){
                object = null;//new ArrayList((List)object);
            }
        }

        TransactionContext.getThreadLocalInstance().setSharedContext("resourceManager.resourcePath", null);

        return object;

    }

    @Override
    public void save(IResource resource, Object object) throws Exception {
        TransactionContext.getThreadLocalInstance().setSharedContext("resourceManager.resourcePath", resource.getPath());

        getStorage().save(resource, object);

        TransactionContext.getThreadLocalInstance().setSharedContext("resourceManager.resourcePath", null);
    }

    @Override
    public InputStream getInputStream(IResource resource) throws Exception {
        return getStorage().getInputStream(resource);
    }

    @Override
    public OutputStream getOutputStream(IResource resource) throws Exception {
        return getStorage().getOutputStream(resource);
    }
}

```


## Configuration in Spring (applicationContext.xml)
```
<!-- case of using local file system -->

    <bean id="storage" class="org.uengine.modeling.resource.LocalFileStorage">
        <property name="localBasePath" value="/usr/filesystem"/>
    </bean>

    <bean class="org.uengine.modeling.resource.ResourceManager" scope="singleton">
        <property name="storage" ref="storage"/>
    </bean>


<!-- case of using Amazon S3 service -->

    <bean id="storage" class="org.uengine.modeling.resource.AmazonS3Storage">
            <property name="amazonS3Bucket" value="${Amazon.S3.Bucket}"/>
            <property name="awsAccessKey" value="${Amazon.AccessKeyID}"/>
            <property name="awsSecretAccessKey" value="${Amazon.SecretAccessKey}"/>
    </bean>

    <bean class="org.uengine.modeling.resource.ResourceManager" scope="singleton">
        <property name="storage" ref="storage"/>
    </bean>

```

## Using URMF

```
@Autowired
ResourceManager resourceManager;

public void test(){
    IResource resource = DefaultResource.createResource("/folder/resource.string");
    Object object = "string object";

    resourceManager.save(resource, object);
    assertTrue(resourceManager.exist(resource));

    Object object2 = resourceManager.load(resource);
    assertEquals(object, object2);
    
    resourceManager.delete(resource);
    assertFalse(resourceManager.exist(resource));
}

```


## Implementing custom Storage

As you see following, you can implement your own storage by following the interface of Storage class. After implementing it, just replace the String bean setting with new implementation.

```
package org.uengine.modeling.resource;

...
public class AmazonS3Storage implements Storage{

    private final static String S3_SPERATOR = "/";

    String amazonS3Bucket;

    String awsAccessKey;

    String awsSecretAccessKey;

    public String getAmazonS3Bucket() {
        return amazonS3Bucket;
    }

    public void setAmazonS3Bucket(String amazonS3Bucket) {
        this.amazonS3Bucket = amazonS3Bucket;
    }

    public String getAwsAccessKey() {
        return awsAccessKey;
    }

    public void setAwsAccessKey(String awsAccessKey) {
        this.awsAccessKey = awsAccessKey;
    }

    public String getAwsSecretAccessKey() {
        return awsSecretAccessKey;
    }

    public void setAwsSecretAccessKey(String awsSecretAccessKey) {
        this.awsSecretAccessKey = awsSecretAccessKey;
    }

    RestS3Service restS3Service;

    @PostConstruct
    public void init() {
        AWSCredentials awsCredentials = new AWSCredentials(getAwsAccessKey(), getAwsSecretAccessKey());
        restS3Service = new RestS3Service(awsCredentials);

        try {
            restS3Service.getOrCreateBucket(getAmazonS3Bucket());
        } catch (S3ServiceException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void delete(IResource resource) {
        try {
            restS3Service.deleteObject(getAmazonS3Bucket(), getS3Path(resource.getPath()));
        } catch (ServiceException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void rename(IResource resource, String newName) {
        try {
            restS3Service.renameObject(getAmazonS3Bucket(), getS3Path(resource.getPath()), getS3Object(newName));
        } catch (ServiceException e) {
            e.printStackTrace();
        } catch (NoSuchAlgorithmException e) {
            e.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void copy(IResource src, String desPath) throws ServiceException, IOException, NoSuchAlgorithmException {
        copy(getS3Path(src.getPath()), desPath);
    }

    //TODO: find out the signal for copying multiple files in the folder someday for performance issue.
    private void copy(String srcPath, String desPath) throws ServiceException, IOException, NoSuchAlgorithmException {
        S3Object[] s3Objects = restS3Service.listObjects(getAmazonS3Bucket(), srcPath, null);

        for(S3Object s3Object : s3Objects) {
            String path = s3Object.getKey();

//            if (path.endsWith("/")) {
//                copy(path, desPath);
//            }else{

                String desObjKey = desPath + path.substring(srcPath.length());
                restS3Service.copyObject(getAmazonS3Bucket(), path, getAmazonS3Bucket(), getS3Object(desObjKey), true);
            //}

        }
    }

    @Override
    public List<IResource> listFiles(IContainer containerResource) throws Exception {
        List<IResource> resourceList = new ArrayList<>();

        String containerPath = getS3Path(containerResource.getPath());
        S3Object[] s3Objects = restS3Service.listObjects(getAmazonS3Bucket(), containerPath, null);

        List<IResource> childList = null;
        for(S3Object s3Object : s3Objects){
            String path = getResourcePath(s3Object.getKey());
            if ( (containerResource.getPath() + "/").equals(path) )
                continue;
            if(path.endsWith("/")) {
                ContainerResource subContainerResource = (ContainerResource) containerResource.getClass().newInstance();

                subContainerResource.setPath(path.substring(0, path.length()-1));
                subContainerResource.setMetaworksContext(new MetaworksContext());
                if ( childList == null ) {
                    resourceList.add(subContainerResource);
                } else {
                    childList.add(subContainerResource);
                }
                childList = new ArrayList<>();
                subContainerResource.setChildren(childList);
            } else {
                if ( childList == null) {
                    resourceList.add(DefaultResource.createResource(path));
                } else {
                    childList.add(DefaultResource.createResource(path));
                }
            }
        }

        return resourceList;
    }

    @Override
    public void createFolder(IContainer containerResource) throws Exception {
        final StorageObject object = new StorageObject(getS3Path(containerResource.getPath()) + "/");
        object.setBucketName(getAmazonS3Bucket());
        object.setContentLength(0);
        object.setContentType("application/x-directory");
        restS3Service.putObject(getAmazonS3Bucket(), object);
//        S3Object object = new S3Object("object");
//        object.setName(getS3Path(containerResource.getPath()));
//        restS3Service.putObject(getAmazonS3Bucket(), object);

    }

    @Override
    public boolean exists(IResource resource) throws Exception {
        return restS3Service.isObjectInBucket(getAmazonS3Bucket(), getS3Path(resource.getPath()));
    }

    @Override
    public Object getObject(IResource resource) throws Exception {

        try{
            S3Object s3Object = restS3Service.getObject(getAmazonS3Bucket(), getS3Path(resource.getPath()));

            Object object = Serializer.deserialize(s3Object.getDataInputStream());

            return object;

        }catch (S3ServiceException e){
            throw new FileNotFoundException(e.getErrorCode());
        }

    }

    @Override
    public void save(IResource resource, Object object) throws Exception {
        //XStream xstream = new XStream();
        String objectXml = Serializer.serialize(object);

        // Create an object containing a greeting string as input stream data.
        S3Object s3Object = getS3Object(resource.getPath());
        ByteArrayInputStream objectIS = new ByteArrayInputStream(objectXml.getBytes(StandardCharsets.UTF_8));
        s3Object.setDataInputStream(objectIS);
        s3Object.setContentLength(objectXml.getBytes(StandardCharsets.UTF_8).length);
        s3Object.setContentType("text/" + resource.getType());

        s3Object = restS3Service.putObject(getAmazonS3Bucket(),s3Object);

        //xstream.toXML(s3Object,System.out);
    }

    @Override
    public InputStream getInputStream(IResource resource) throws Exception {

        try {
            S3Object s3Object = restS3Service.getObject(getAmazonS3Bucket(), getS3Path(resource.getPath()));
            return s3Object.getDataInputStream();
        }catch (S3ServiceException e){
            throw new IOException(e.getErrorCode());
        }
    }

    @Override
    public OutputStream getOutputStream(final IResource resource) throws Exception {

        //since there's no interface for accessing the output stream directly by the JetS3 library, implement it.
        OutputStream outputStream = new OutputStream() {
            ByteArrayOutputStream bao = new ByteArrayOutputStream();
            String tenantId = TenantContext.getThreadLocalInstance().getTenantId();

            @Override
            public void write(int b) throws IOException {
                bao.write(b);
            }

            @Override
            public void flush() throws IOException {

                try{
                    String originalTenantId = TenantContext.getThreadLocalInstance().getTenantId();
                    new TenantContext(tenantId);


                    S3Object s3Object = getS3Object(resource.getPath());
                    ByteArrayInputStream objectIS = new ByteArrayInputStream(bao.toByteArray());
                    s3Object.setDataInputStream(objectIS);
                    s3Object.setContentLength(bao.toByteArray().length);
                    s3Object.setContentType("text/" + resource.getType());

                    s3Object = restS3Service.putObject(getAmazonS3Bucket(),s3Object);


                    new TenantContext(originalTenantId);
                }catch (Exception e){
                    throw new IOException(e);
                }
            }

            @Override
            public void close() throws IOException {
               // flush();
            }
        };

        return outputStream;
    }

    private S3Object getS3Object(String path) throws IOException, NoSuchAlgorithmException {
        return new S3Object(getS3Path(path));
    }

    private String getS3Path(String path){
        String tenantBasePath = getTenantBasePath();

        String fullPath = (tenantBasePath + path).replace("/", S3_SPERATOR);

        return fullPath;
    }

    private String getResourcePath(String path){
        String basePath = getTenantBasePath();
        int len = basePath.length();
        return path.substring(len).replace(S3_SPERATOR,"/");
    }

    private String getTenantBasePath() {
        String tenantId = TenantContext.getThreadLocalInstance().getTenantId();

        if(tenantId==null){
            tenantId = "default";
        }

        return tenantId + "/";
    }

    @Override
    public void move(IResource src, IContainer container) {
        try {
            String bucketName = getAmazonS3Bucket();
            restS3Service.moveObject(bucketName, src.getName(), bucketName,
                    getS3Object(container.getPath() + "/" + src.getName()), false);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}


```

# Working with UMF

Working with UMF and URMF, URMF is empowered with modeling time support by UMF.
See following example:

```

public class SampleWorkbench{
   EditorPanel editorPanel;
		public EditorPanel getEditorPanel() {
			return editorPanel;
		}
		public void setEditorPanel(EditorPanel editorPanel) {
			this.editorPanel = editorPanel;
		}

   @Autowired
   ResourceManager resourceManager;

   @ServiceMethod
   public void openModeler(){
      IResource resource = DefaultResource.createResource("folder/test.process");
      resource.open();
   }

}

```

URMF finds the modeler for the resource file - 'test.process', by substitution with the extension name with modeler class name - org.uengine.modeling.resources.ProcessModeler - it creates the modeler and calls the 'setModel(object..)' method of IModeler and it refresh EditorPanel automatically.


See the org.uengine.modeling.resource.Workbench. Workbench is completely implemented the eclipse-like workbench which includes toolbar and explorer-like resource navigator based on URMF and UMF. Just overriding the Workbench class, you can implement diverse modeling tools like Essencia.