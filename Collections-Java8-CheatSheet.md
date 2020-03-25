```
import java.util.*;

import java.util.stream.Collectors;

/**
 * List.stream() converts List to Stream
 * We then start using Stream functions
 * stream().collect(Collectors.list()) converts stream to List
 *
 * Ref: https://www.journaldev.com/2774/java-8-stream
 *
 */
public class Main {

    public static void main(String[] args) throws Exception {

        List < Integer > input = new ArrayList < > ();
        for (int i = 0; i < 20; i++) input.add(i);

        //_filter(input);

        //_map(Arrays.asList("avishek", "jeremy", "sandhya", "josh", "musse"));

        //_sort(Arrays.asList(new Integer[]{5,2,3,1,4}));

        //_flatMap(Arrays.asList(Arrays.asList("One", "Two"), Arrays.asList("Three", "Four"), Arrays.asList("Five", "Six")));

        //_reduce(Arrays.asList(1,2,3,4,5));

        //_match(Arrays.asList(1,3,6,8,10));

        _findFirst(Arrays.asList(1, 3, 5, 8, 2, 4));
    }

    /**
     * These are Intermediate Operations.
     * These are the operations that operate on each element.
     */

    /**
     * Performing a filter on each element and returns only those elements that passes the condition of the filter.
     * @param list
     */
    private static void _filter(List < Integer > list) {
        //Filtering elements greater than 10
        List < Integer > result = list.stream().filter(e - > e > 10).collect(Collectors.toList()); //number greater than 10

        //Iterating elements
        result.stream().forEach(e - > {
            int r = e * 100;
            System.out.print(r + " ");
        });
    }


    /**
     * Something like filter but we can pass a whole function where we can write multiple line of comments and not just a condition.
     * @param list
     */
    private static void _map(List < String > list) {
        System.out.println();
        List < String > containsAlphabetA = list.stream().map(e - > {
            if (e.toLowerCase().indexOf('a') != -1) {
                return e;
            } else return null;
        }).collect(Collectors.toList());

        System.out.println(containsAlphabetA);
    }

    /**
     * Sorting the elements in ascending or descending order.
     * @param list
     */
    private static void _sort(List < Integer > list) {
        List < Integer > ascending = list.stream().sorted().collect(Collectors.toList());
        List < Integer > descending = list.stream().sorted(Collections.reverseOrder()).collect(Collectors.toList());
        System.out.println(ascending);
        System.out.println(descending);
    }

    /**
     * Flattens nested list to single list.
     * @param list
     */
    private static void _flatMap(List < List < String >> list) {

        List < String > flattenedList = list.stream().flatMap(e - > e.stream()).collect(Collectors.toList());

        System.out.println(flattenedList);

    }

    /**
     * Terminal Operations: They process all the elements and eventually return a single computed result.
     */


    /**
     * performs a binary operation on two elements a and b. The result will then perform the same operation with the
     * next element
     * @param list
     */
    private static void _reduce(List < Integer > list) {
        Optional < Integer > result = list.stream().reduce((i, j) - > {
            return i * j;
        });
        System.out.println(result.get());
    }

    /**
     * Performs a match on the elements
     * @param list
     */
    private static void _match(List < Integer > list) {
        boolean hasElementLessThan5 = list.stream().anyMatch(e - > e < 5);

        boolean allElementThan5 = list.stream().allMatch(e - > e < 5);

        boolean noElementLessThan5 = list.stream().noneMatch(e - > e == 5);

        System.out.println(hasElementLessThan5);
        System.out.println(allElementThan5);
        System.out.println(noElementLessThan5);
    }

    /**
     * Find the first element that satiesfies the condition.
     * @param list
     */
    private static void _findFirst(List < Integer > list) {
        Optional < Integer > firstEventElement = list.stream().filter(e - > e % 2 == 0).findFirst();
        System.out.println(firstEventElement.get());
    }
}
```