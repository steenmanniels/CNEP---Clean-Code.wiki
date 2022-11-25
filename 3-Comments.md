# Principe 3 - Comments
"Comments are, at best, a necessary evil."

## 7 Voorbeelden van _goede_ comments
### 1. Legal
```
/*
 * Copyright (c) 2016-present, RxJava Contributors.
 *
 * Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in
 * compliance with the License. You may obtain a copy of the License at
 *
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software distributed under the License is
 * distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See
 * the License for the specific language governing permissions and limitations under the License.
 */
```
### 2. Informatief
```
// Format matched kk:mm:ss EEE, MMM dd, YYYY
Pattern timeMatcher = Pattern.compile("
    \\d*:\\d*:\\d* \\w*, \\w* \\d*, \\d*
");
```
### 3. Intentieverklarend/domeinspecifiek
```
for (Patient patient : originalPatientList) {
    /* Patients without a valid SKN are
     * legally not allowed to be treated by this type of care */
    if (patient.getSkn().isValid()) {
        filteredPatientList.add(patient);
    }
}
```
### 4. Verduidelijking
```
public void testCompareTyp() throws Exception {
    WikiPagePath a = PathParser.parse("PageA");
    WikiPagePath ab = PathParser.parse("PageA.PageB");
    WikiPagePath b = PathParser.parse("PageB");
 
    assertTrue(a.compareTo(a) == 0);    // a == a
    assertTrue(a.compareTo(b) != 0);    // a != a
    assertTrue(ab.compareTo(ab) == 0);  // ab == ab
    assertTrue(a.compareTo(b) == -1);   // a < b
    // etc...
}
```
### 5. Waarschuwing
```
// This will take a few minutes,
// only run if prepared to wait
public void _testWithReallyBigFile(
{
    writeLinesToFile(1000000)
    // ...
```
### 6. TODO's
```
// TODO: Support localization of request responses
public class HttpResponse {
 
    void addHeader(String name, String value) {
        // ...
    }
 
    boolean containsHeader(String name) {
        // ...
    }
}
```
### 7. Javadoc voor public API's
```
package java.io;

public class File implements Serializable {

    /**
     * Internal constructor for already-normalized pathname strings.
     * The parameter order is used to disambiguate this method from the
     * public(File, String) constructor.
     */
    private File(String child, File parent) {
        assert parent.path != null;
        assert (!parent.path.equals(""));
        this.path = fs.resolve(parent.path, child);
        this.prefixLength = parent.prefixLength;
    }

// ...
}
```

## 10 Voorbeelden van _slechte_ comments
### 1. 'Mompel'-comments
```
static ClusterState setLocalNode(final ClusterState clusterState, DiscoveryNode localNode) {
    // This should probably be done differently...
    return ClusterState.builder(clusterState)
        .nodes(DiscoveryNodes.builder().add(localNode).localNodeId(localNode.getId()).build())
        .build();
}
```
### 2. Overbodige comments
```
// Checks if queue is empty. If empty, return true.
// We should use this return value to do something
// somewhere else. When the queue is empty, for example,
// it makes no sense to iterate through it.
@Override
public boolean isEmpty() {
    return queue.isEmpty();
}
```
### 3. Misleidende/incorrecte comments
```
// Waits for this to be disposed, then returns true
@Override
public boolean isDisposed() {
    return DisposableHelper.isDisposed(this.get());
}
```
### 4. 'Verplichte' comments
```
/**
 * @param bytes Bytes to add to array
 * @param offset Offset of bytes in array
 * @param length Length of this array
 */
public BytesArray(byte[] bytes, int offset, int length) {
    this.bytes = bytes;
    this.offset = offset;
    this.length = length;
}
```
### 5. Ruis
```
public class AnimatedZoomJob
    extends AnimatedViewPortJob implements Animator.AnimatorListener
{
    // Zoom value
    private int zoom
    // Max value of zoom
    private int maxZoom;

    // Default constructor
    public AnimatedZoomJob() {
        // ...
    }
}
```
### 6. Enge ruis
```
/** The name. */
private String name;

/** The version. */
private String version;

/** The license. */
private String license;

/** The version. */
private String info;
```
### 7. Comments i.p.v. functies/variables
**FOUT**
```
// Check to see if the employee is eligible for full benefits
if ((employee.flags & HOURLY_FLAG) &&
   (employee.age > 65))
```
**GOED**
```
if (employee.isEligibleForFullBenefits())
```
### 8. Gecommente code
```
protected void onDraw(Canvas canvas) {
    super.onDraw(canvas);

    if (mData == null)
        return;

    // if (mYAxis.isEnabled())
    //     mYAxisRenderer.computeAxis(mYAxis.mAxisMinimum, mYAxis.mAxisMaximum, mYAxis.isInverted());

    if (mXAxis.isEnabled())
        mXAxisRenderer.computeAxis(mXAxis.mAxisMinimum, mXAxis.mAxisMaximum, false);

    mXAxisRenderer.renderAxisLabels(canvas);
}
```
### 9. 'Too much information' comments
```
/**
 * I like to creep around my home and act like a goblin
 *
 * I don’t know why but I just enjoy doing this. Maybe it’s
 * my way of dealing with stress or something but I just
 * do it about once every week. Generally I’ll carry around
 * a sack and creep around in a sort of crouch-walking position
 * making goblin noises, then I’ll walk around my house and
 * pick up various different “trinkets” and put them in my bag...
 */
public class TestSubscriber
    implements FlowableSubscriber, Subscription {
```
### 10. Javadoc voor private API's
```
/**
 * @param httpUrl - Url of the target service
 * @param queryParams - Query parameters to pass
 * @return : Effective url
 */
public String handleUrlAndQueryParams(String httpUrl, Map queryParams) {
    if ((queryParams != null) && (!queryParams.isEmpty())) {
        httpUrl = setQueryParams(httpUrl, queryParams);
    }
    return httpUrl;
}
```