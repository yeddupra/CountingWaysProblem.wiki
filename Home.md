import java.util.ArrayList;
import java.util.Arrays;
import java.math.BigInteger;

public class Solution {

    public static void main(String[] arg) 
    {
      String[] args = {"3", "1 2 3", "1 6"};
        /* Enter your code here. Read input from STDIN. Print output to STDOUT. Your class should be named Solution. */
        System.out.println("No. of  command line arguments passed =" + args.length);
        if(args.length>0)
        {
            for (Integer i = 0; i < args.length; ++i)
            {
                System.out.print("args["+i + "] contains ::"+args[i]+"\n");
            }
            Integer sum =  Integer.valueOf(args[0]);
            String[] values = args[1].split(" ");
            int[] numbers = new int[values.length];
            for(int i = 0;i < values.length;i++)
            {
                numbers[i] = Integer.parseInt(values[i]);
            }
            BigInteger count = BigInteger.ZERO;
            values = args[2].split(" ");
            Integer min = Integer.parseInt(values[0]);
            Integer max = Integer.parseInt(values[1]);
            for (int i=min; i<=max ;i++) 
            {
                count = count.add(countSums(i, numbers));
                System.out.println("F("+i+")="+ countSums(i, numbers)+ "\n");
            }
            System.out.println("Possible Combinations ="+count +"\n");
        }      
        else
            {
            System.out.println("No command line arguments  passed!");
        }
    }
    
    
    private static BigInteger countSums(int amount, int[] coins){
        final int n = coins.length;
        int cycle = 0;
        for (int c : coins)
            if (c <= amount && c >= cycle)
                cycle = c + 1;
        cycle *= n;
        BigInteger[] table = new BigInteger[cycle];
        Arrays.fill(table, 0, n, BigInteger.ONE);
        Arrays.fill(table, n, cycle, BigInteger.ZERO);
 
        int pos = n;
        for (int s = 1; s <= amount; s++) {
            for (int i = 0; i < n; i++) {
                if (i == 0 && pos >= cycle)
                    pos = 0;
                if (coins[i] <= s) {
                    final int q = pos - (coins[i] * n);
                    table[pos] = (q >= 0) ? table[q] : table[q + cycle];
                }
                if (i != 0)
                    table[pos] = table[pos].add(table[pos - 1]);
                pos++;
            }
        }
 
        return table[pos - 1];
    }
}
