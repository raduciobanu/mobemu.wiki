# Implementing a mobility trace parser

In order to implement a new mobility trace parser in MobEmu, the first step is to implement the _Parser_ interface:

```java
public interface Parser {

    /**
     * Number of milliseconds in a second.
     */
    static final long MILLIS_PER_SECOND = 1000L;
    /**
     * Number of milliseconds in a minute.
     */
    static final long MILLIS_PER_MINUTE = 60 * MILLIS_PER_SECOND;

    /**
     * Gets the contact data contained in a mobility trace.
     *
     * @return a {@link Trace} object containing the parsed trace
     */
    Trace getTraceData();

    /**
     * Gets the context data contained in a mobility trace.
     *
     * @return a map of {@link Context} objects for each node
     */
    Map<Integer, Context> getContextData();

    /**
     * Gets the social network contained in a mobility trace.
     *
     * @return a boolean matrix representing the social network
     */
    boolean[][] getSocialNetwork();

    /**
     * Gets the number of nodes participating in this trace.
     *
     * @return the number of nodes in this trace
     */
    int getNodesNumber();
}
```

Let's assume that we are parsing a trace that contains information about all the components we are interested in: contacts, social connections, and interests. We create a class that implements _Parser_ and declare private variables for the three components, as well as one for the number of nodes in the trace. We also create a constructor where we call a private static method that parses the trace and fills in the variables declared:

```java
public class MyParser implements Parser {

    private int nodesCount = 0;
    private Trace trace;
    private Map<Integer, Context> context;
    private boolean[][] socialNetwork;

    public MyParser() {
        parseTrace();
    }

    [...]

}
```

The _parseTrace_ function will parse three separate files, one for each component. We begin with the contacts file, and let's assume it has the following format:

`observer,observed,start,stop`

_observer_ is the ID of the node observing the contact, _observed_ is the ID of the node seen, _start_ is the start time of the contact, and _stop_ is the time when the contact ends. For each contact specified as such in the file, we have to create a _Contact_ object and add it to the _Trace_. Thus, the implementation for the first part of the _parseTrace_ function would look as follows:

```java
private void parseTrace() {
    // parse contacts
    trace = new Trace("My trace");

    // start and end time of the trace
    long end = Long.MIN_VALUE;
    long start = Long.MAX_VALUE;

    try {
        FileInputStream fstream = new FileInputStream("traces" + File.separator + "mytrace_contacts.dat");
        try (DataInputStream in = new DataInputStream(fstream)) {
            BufferedReader br = new BufferedReader(new InputStreamReader(in));

            String line;
            while ((line = br.readLine()) != null) {
                String[] tokens = line.split(",");

                // IDs should start from 0 and be consecutive
                int observerID = Integer.parseInt(tokens[0]);
                int observedID = Integer.parseInt(tokens[1]);

                // trace is in seconds from Linux epoch
                long contactStart = Long.parseLong(tokens[2]) * MILLIS_PER_SECOND;
                long contactEnd = Long.parseLong(tokens[3]) * MILLIS_PER_SECOND;

                // compute trace duration
                if (contactEnd > end) {
                    end = contactEnd;
                }

                // compute trace zero time
                if (contactStart < start) {
                    start = contactStart;
                }

                if (observerID > nodesCount) {
                    nodesCount = observerID;
                }

                if (observedID > nodesCount) {
                    nodesCount = observedID;
                }

                trace.addContact(new Contact(observerID, observedID, contactStart, contactEnd));
            }
        }
    } catch (IOException | NumberFormatException e) {
        System.err.println("My Parser exception: " + e.getMessage());
    }

    // set start and end time for the trace
    trace.setStartTime(start);
    trace.setEndTime(end);

    // set trace sample time
    trace.setSampleTime(MILLIS_PER_SECOND);

    // set the final nodes number
    ++nodesCount;

    [...]

}
```

Node IDs should start from 0 and be consecutive, and the timestamps should be in milliseconds from the Linux epoch. If the trace is not in milliseconds, the timestamps should be converted before the _Contact_ object is created, but the sample time can be set to the correct value, for efficiency. For example, in our code the timestamp is in seconds from Jan 1, 1970, so we have to multiply by 1000, and we also set the trace sample time to 1000. We also count the number of nodes in the trace, using the _nodesCount_ variable.

For the social network file, let's assume the following format, where there is a social connection between two nodes if they appear as a pair:

`node1,node2`

For the implementation, we simply need to set the _socialNetwork_ matrix to _true_ where there is a social connection between two nodes:

```java
private void parseTrace() {

    [...]

    // parse the social connections file
    socialNetwork = new boolean[nodesCount][nodesCount];

    try {
        FileInputStream fstream = new FileInputStream("traces" + File.separator + "mytrace_social.dat");
        try (DataInputStream in = new DataInputStream(fstream)) {
            BufferedReader br = new BufferedReader(new InputStreamReader(in));

            String line;
            while ((line = br.readLine()) != null) {
                String[] tokens = line.split(",");

                int node1 = Integer.parseInt(tokens[0]);
                int node2 = Integer.parseInt(tokens[1]);

                socialNetwork[node1][node2] = true;
                socialNetwork[node2][node1] = true;
            }
        }
    } catch (IOException | NumberFormatException e) {
        System.err.println("My Parser exception: " + e.getMessage());
    }

    [...]

}
```

Finally, let's assume that the interests file looks as follows:

`node_id,interest1,interest2,...`

There is the ID of a node on each line, followed by the node's interests, which are integer value starting from 0. The final part of the _parseTrace_ function would thus look as follows:

```java
private void parseTrace() {

    [...]

    // parse the interests file
    context = new HashMap<>();

    // initialize context map
    for (int i = 0; i < nodesCount; i++) {
        context.put(i, new Context(i));
    }

    try {
        FileInputStream fstream = new FileInputStream("traces" + File.separator + "mytrace_interests.dat");
        try (DataInputStream in = new DataInputStream(fstream)) {
            BufferedReader br = new BufferedReader(new InputStreamReader(in));

            String line;
            while ((line = br.readLine()) != null) {
                String[] tokens = line.split(",");

                // read user ID and get Context object
                int userID = Integer.parseInt(tokens[0]);
                Context contextItem = context.get(userID);

                // for each node interest, add topics
                for (int i = 1; i < tokens.length; i++) {
                    contextItem.addTopic(new Topic(Integer.parseInt(tokens[i]), 0));
                }
            }
        }
    } catch (IOException | NumberFormatException e) {
        System.err.println("My Parser exception: " + e.getMessage());
    }
}
```

Thus, for each new topic parsed, a new _Topic_ object is added to the _Context_ object specific for the current node.

After the parsing is done, we simply implement the four functions of the interface, returning the local variables we previously filled:

```java
@Override
public Trace getTraceData() {
    // sort trace by contact start time
    trace.sort();
    return trace;
}

@Override
public Map<Integer, Context> getContextData() {
    return context;
}

@Override
public boolean[][] getSocialNetwork() {
    return socialNetwork;
}

@Override
public int getNodesNumber() {
    return nodesCount;
}
```

MobEmu currently offers support for the following mobility traces or models:

* [GeoLife](https://www.microsoft.com/en-us/download/details.aspx?id=52367)
* [HCMM](http://www.sciencedirect.com/science/article/pii/S0140366410000514)
* [Haggle](http://crawdad.org/cambridge/haggle/20090529/)
* [NCCU](http://www.cs.nccu.edu.tw/~d10003/)
* [NUS](http://crawdad.org/nus/contact/20060801/)
* [Sigcomm](http://crawdad.org/thlab/sigcomm2009/20120715/)
* [SocialBlueConn](http://crawdad.org/unical/socialblueconn/20150208/)
* [St. Andrews](http://crawdad.org/st_andrews/sassy/20110603/)
* [UPB](http://crawdad.org/upb/mobility2011/20120618/)