# Combination-Sum
Combination Sum 
class Solution:
    def combinationSum(self, c, t):
        r = []
        def dfs(i, s, cur):
            if s == t:
                r.append(list(cur))
                return
            if s > t:
                return
            if i == len(c):
                return
            cur.append(c[i])
            dfs(i, s + c[i], cur)
            cur.pop()
            dfs(i + 1, s, cur)
        dfs(0, 0, [])
        return r