import java.util.*;

class Edge {
    int dest, weight;
    Edge(int dest, int weight) {
        this.dest = dest;
        this.weight = weight;
    }
}

public class DijkstraAlgorithm {

    // Dijkstra function
    public static void dijkstra(int V, ArrayList<Edge>[] graph, int src) {
        int[] dist = new int[V];             // Distance array
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[src] = 0;

        // Priority queue: [distance, vertex]
        PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[0]));
        pq.add(new int[]{0, src});

        while (!pq.isEmpty()) {
            int[] curr = pq.poll();
            int u = curr[1];
            int d = curr[0];

            if(d > dist[u]) continue; // Skip if already found shorter distance

            for (Edge edge : graph[u]) {
                int v = edge.dest;
                int w = edge.weight;
                if (dist[u] + w < dist[v]) {
                    dist[v] = dist[u] + w;
                    pq.add(new int[]{dist[v], v});
                }
            }
        }

        // Print shortest distances
        System.out.println("Vertex \t Distance from Source");
        for (int i = 0; i < V; i++) {
            System.out.println(i + " \t " + dist[i]);
        }
    }

    public static void main(String[] args) {
        int V = 5; // Number of vertices
        ArrayList<Edge>[] graph = new ArrayList[V];
        for (int i = 0; i < V; i++) {
            graph[i] = new ArrayList<>();
        }

        // Adding edges (u -> v, weight)
        graph[0].add(new Edge(1, 10));
        graph[0].add(new Edge(4, 5));
        graph[1].add(new Edge(2, 1));
        graph[1].add(new Edge(4, 2));
        graph[2].add(new Edge(3, 4));
        graph[3].add(new Edge(2, 6));
        graph[3].add(new Edge(0, 7));
        graph[4].add(new Edge(1, 3));
        graph[4].add(new Edge(2, 9));
        graph[4].add(new Edge(3, 2));

        dijkstra(V, graph, 0); // Run Dijkstra from source vertex 0
    }
}
